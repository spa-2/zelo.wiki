> 🏠 [Home](Home) › 🏗️ 설계 › **AWS 인프라 구성**

# ☁️ AWS 인프라 구성

> 운영(prod)과 부하 테스트(dev) 환경이 **어떻게 생겼고 어떻게 흐르는지**를 정리한다.
> 각 구성 요소를 **왜 골랐는지**는 [AWS 인프라 선택 근거](aws-인프라), **코드가 어떻게 짜였는지**는 [Terraform 구성](테라폼-구성)을 본다.

## 1. 한눈에 보기

![prod 구성도](images/prod-architecture.drawio.png)

<!-- draw.io에서 docs/diagrams/prod-architecture.drawio 를 "내 다이어그램 포함 PNG"로 내보내 위키 저장소 images/ 에 올린다 -->

| 구성 | 내용 |
|---|---|
| 리전 / AZ | ap-northeast-2, 가용영역 2a · 2c |
| 네트워크 | VPC `10.0.0.0/16`, Public · Private · Data 서브넷을 AZ마다 하나씩 (총 6개) |
| 진입점 | **CloudFront 하나뿐**. 화면(`/*`)은 S3, API(`/api/*`)는 ALB로 보낸다 |
| 컴퓨팅 | Private 서브넷의 Auto Scaling Group, Spring Boot 컨테이너(Docker) 2~4대 |
| 데이터베이스 | RDS PostgreSQL 16 **Multi-AZ** (`db.m7g.large`), 암호화, 백업 7일, 삭제 보호 |
| 캐시 · 락 | ElastiCache Redis, Primary 1 + Replica 1 (자동 장애 조치, Multi-AZ, 전송·저장 암호화) |
| 설정 · 시크릿 | SSM Parameter Store (`/zelo/prod/...`), 앱이 기동할 때 직접 읽는다 |
| 이미지 | ECR (dev와 공유) |
| 모니터링 | CloudWatch Logs · 알람, Prometheus + Grafana (별도 EC2) |
| 메일 | SES |
| 배포 | GitHub Actions + OIDC (장기 액세스 키 없음) → ECR → SSM → Instance Refresh |

## 2. 네트워크 구조와 이중화

| 서브넷 | 대역 (AZ-a / AZ-c) | 들어 있는 것 | 인터넷 경로 |
|---|---|---|---|
| Public | `10.0.0.0/24` / `10.0.1.0/24` | ALB(2 AZ), NAT Gateway(AZ-a), Bastion, Monitoring | Internet Gateway |
| Private | `10.0.10.0/24` / `10.0.11.0/24` | 앱 EC2 (ASG) | NAT Gateway를 통해 나가기만 가능 |
| Data | `10.0.20.0/24` / `10.0.21.0/24` | RDS, ElastiCache | 없음 |

- 앱, DB, Redis에는 **공인 IP가 없다.** 밖에서 앱으로 들어오는 길은 ALB뿐이다.
- S3는 VPC Gateway Endpoint로 접근한다.
- 보안그룹은 서로를 참조해서 연다. Redis는 앱 보안그룹에서만, RDS는 앱과 Bastion 보안그룹에서만 들어올 수 있다.

### 장애 시나리오

| 상황 | 결과 |
|---|---|
| 앱 서버 1대 장애 | ALB 헬스체크 실패 → ASG(`ELB` 헬스체크)가 서버를 교체한다. 나머지 서버가 받는다 |
| AZ 하나 장애 | ALB가 다른 AZ의 앱으로 보낸다. RDS는 Standby로 **자동 전환(failover)**, Redis는 Replica가 Primary로 승격된다 |
| RDS Primary 장애 | Multi-AZ가 Standby로 전환한다 (DNS가 바뀌므로 연결이 잠시 끊긴다) |
| 배포 중 서버 교체 | 새 서버를 먼저 띄우고 헬스체크를 통과한 뒤 기존 서버를 지운다 |

## 3. 사용자 접속 흐름

```mermaid
sequenceDiagram
    autonumber
    actor U as 사용자 브라우저
    participant R as Route 53
    participant CF as CloudFront
    participant FN as CloudFront Function
    participant S3 as S3
    participant ALB as ALB
    participant APP as Spring Boot 앱
    participant RD as Redis
    participant DB as RDS PostgreSQL

    U->>R: zelo.wyshin.click 조회
    R-->>U: CloudFront 주소
    Note over U,S3: 화면 요청
    U->>CF: GET / (HTTPS)
    CF->>S3: 정적 파일 조회 (확장자 없는 경로는 index.html로 변환)
    S3-->>U: index.html, JS

    Note over U,DB: API 요청 (/api/*), 같은 도메인이라 CORS가 없다
    U->>CF: POST /api/users/login
    CF->>FN: viewer-request 실행
    FN-->>CF: X-Viewer-Ip 헤더를 접속자 실제 IP로 덮어씀
    CF->>ALB: api-origin.wyshin.click 으로 HTTPS + 비밀 헤더 X-Origin-Verify
    alt 비밀 헤더가 맞음
        ALB->>APP: HTTP 8080 으로 전달
        APP->>APP: ClientIpFilter 로 접속자 IP 확정 → JWT 필터 → 컨트롤러
        APP->>RD: 로그인 시도 횟수, 캐시, 분산락
        APP->>DB: 사용자 조회, 저장
        APP-->>U: 응답 (refresh 쿠키는 SameSite=Strict)
    else 헤더가 없거나 틀림 (ALB 직접 접근)
        ALB-->>U: 403 Forbidden
    end
```

### 같은 도메인으로 묶은 이유
화면과 API가 같은 도메인(`zelo.wyshin.click`)이라 **CORS 설정이 필요 없고**, refresh 쿠키를 `SameSite=Strict`로 막아도 정상 동작한다.

### 접속자 IP와 비밀 헤더
로그인과 이메일 인증의 횟수 제한은 **접속자 IP**를 키로 쓴다. CloudFront 뒤에서는 `getRemoteAddr()`가 접속자가 아니라 CloudFront 엣지 IP가 되어서, 서로 다른 사람이 한 사람처럼 묶인다.

1. CloudFront 함수가 접속자 IP를 `X-Viewer-Ip` 헤더에 **덮어써서** 클라이언트가 보낸 값을 지운다.
2. 앱의 `ClientIpFilter`가 이 헤더를 IP 형식으로 검증해서 `getRemoteAddr()`로 쓴다 (운영 프로파일에서만 켜진다).
3. 그런데 ALB 주소로 **직접** 요청하면 이 헤더를 마음대로 바꿀 수 있어서 제한을 우회할 수 있다. 그래서 CloudFront만 아는 비밀 헤더(`X-Origin-Verify`)를 ALB가 확인하고, 없으면 403을 돌려준다.

검증은 이렇게 했다: IP별 키(`LOGIN_ATTEMPT:` + SHA-256(이메일 + IP))가 접속자마다 다른 해시로 쌓이는 것을 Redis에서 확인했고, ALB 직접 요청은 403, CloudFront 경유는 200이다.

## 4. 배포 흐름

### 백엔드 (main 머지 = prod, dev 머지 = dev)

```mermaid
sequenceDiagram
    autonumber
    actor Dev as 개발자
    participant GH as GitHub Actions
    participant IAM as AWS IAM (OIDC)
    participant ECR as ECR
    participant SSM as SSM Parameter Store
    participant ASG as Auto Scaling Group
    participant EC2 as 새 앱 EC2
    participant ALB as ALB

    Dev->>GH: PR 머지 (2명 승인 + 빌드 테스트 통과)
    GH->>GH: CI job 실행 (build.yml 재사용), 실패하면 여기서 중단
    GH->>IAM: OIDC로 역할 요청 (main 브랜치만 prod 역할 허용)
    IAM-->>GH: 임시 자격 증명
    GH->>ECR: Docker 이미지 빌드 후 push (태그 = 커밋 해시)
    GH->>SSM: /zelo/prod/deploy/image_tag 를 새 태그로 갱신
    GH->>ASG: Instance Refresh 시작
    ASG->>EC2: 새 인스턴스 부팅
    EC2->>SSM: image_tag 와 앱 설정 읽기
    EC2->>ECR: 이미지 pull 후 컨테이너 실행
    ALB->>EC2: 헬스체크 9292 /actuator/health
    EC2-->>ALB: 200 OK (통과하면 트래픽 전환)
    alt 헬스체크 실패
        GH->>SSM: 이전 image_tag 로 되돌림
        GH->>ASG: 새로고침 취소
    end
```

- 배포가 겹치면 진행 중인 배포는 끝까지 두고 기다리는 배포는 최신 하나만 남긴다 (`cancel-in-progress` 끔).
- 환경별로 저장소 변수가 `true`일 때만 배포한다 (prod `DEPLOY_ENABLED_PROD`, dev `DEPLOY_ENABLED`).
- 설정(DB, Redis, 시크릿)은 **이미지에 넣지 않고** 앱이 기동할 때 SSM에서 읽는다. 값을 바꾸면 서버를 교체해야 반영된다.

### 프론트 (zeloFront 저장소, main 머지)

```mermaid
flowchart LR
    A[main 머지] --> B[GitHub Actions]
    B --> C[npm ci / npm run build]
    C --> D[OIDC로 AWS 역할 획득<br/>main 브랜치만 허용]
    D --> E[S3 sync --delete<br/>해시 붙은 에셋 1년 캐시<br/>index.html은 no-cache]
    E --> F[CloudFront<br/>/index.html 캐시 무효화]
```

### 인프라 (Terraform)
`terraform/**` 변경은 앱 배포를 시작하지 않는다. 담당자가 로컬에서 `workspace`를 확인하고 `plan`, `apply`를 실행하며, 상태는 S3 백엔드에 저장한다(`use_lockfile`로 잠금).

## 5. 보안 경계

| 구간 | 규칙 |
|---|---|
| 인터넷 → CloudFront | 유일한 공개 진입점 (HTTPS) |
| CloudFront → ALB | HTTPS + 비밀 헤더 `X-Origin-Verify`. 헤더가 없으면 ALB가 403 |
| ALB → 앱 | HTTP 8080 (VPC 안) |
| 앱 → Redis | 6379, TLS + AUTH 토큰, 앱 보안그룹에서만 |
| 앱 → RDS | 5432, SSL 강제(`rds.force_ssl=1`), 앱·Bastion 보안그룹에서만 |
| Bastion, Grafana | 허용된 개발자 IP에서만 (SSH 22, Grafana 3000) |
| 앱 서버 권한 | IAM 역할로 SSM 읽기, ECR pull, CloudWatch Logs 쓰기, SES 발송만 |
| GitHub Actions | OIDC로 브랜치별 역할을 받는다 (main = prod 역할, dev = dev 역할) |

Spring Security는 stateless JWT 필터를 쓰고, `/api/admin/**`은 관리자 권한이 필요하다. 운영 점검 포트(9292)의 헬스체크와 지표도 같은 필터 체인을 거쳐서 허용 경로에 따로 열어 두었다.

## 6. 모니터링과 알림

- **로그**: 컨테이너 로그를 `awslogs` 드라이버로 CloudWatch Logs(`/zelo/prod/app`, 서버별 스트림, 30일 보관)에 직접 보낸다. 서버가 죽어도 로그가 남는다.
- **지표**: Prometheus가 앱의 9292 포트를 수집하고 Grafana가 보여준다. Grafana는 CloudWatch 데이터소스로 RDS, ALB, ElastiCache 지표와 로그도 조회한다.
- **알림**: CloudWatch 알람(비정상 호스트, 5xx, RDS CPU·스토리지, Redis CPU·메모리) → SNS → 이메일 + Slack.
- **알람을 CloudWatch에 둔 이유**: 수집기(Grafana)가 죽으면 Grafana 알림도 같이 멈춘다. 그래서 핵심 알림은 서버 밖에서 건다.

## 7. dev(부하 테스트) 환경과의 차이

![dev 구성도](images/dev-architecture.drawio.png)

dev는 필요할 때만 만들고(`terraform apply -var-file=envs/dev.tfvars`) 끝나면 destroy한다.

| | dev | prod |
|---|---|---|
| 용도 | 부하 테스트 | 운영 |
| 접속 경로 | k6 부하기(별도 VPC) → ALB 공개 주소 (HTTP 80) | 사용자 → CloudFront → ALB (HTTPS) |
| 프론트(S3, CloudFront) | 없음 | 있음 |
| ALB 비밀 헤더 검증 | 없음 | 있음 |
| 앱 서버 | ASG 1~2대, 헬스체크 `EC2` | ASG 2~4대, 헬스체크 `ELB` |
| DB | 단일 AZ, 삭제 보호 꺼짐 | Multi-AZ, 삭제 보호, 백업 7일 |
| Redis | EC2에 직접 설치, TLS 없음 | ElastiCache, TLS, 복제본 |
| 로그 | Alloy → Loki → Grafana | CloudWatch Logs |
| 외부 연동(모드) | `fake` | SSM 값으로 지정 (`real`) |
| 시드 | 부하 테스트 시드(주문 10만 건 등) | 꺼짐 |
| Terraform 상태 | workspace `dev` | workspace `prod` |

- 두 환경은 **리소스 이름과 SSM 경로에 환경 이름이 들어가고**(`zelo-prod-*`, `/zelo/prod/...`), VPC와 데이터베이스도 따로라서 동시에 떠 있어도 겹치지 않는다. ECR 저장소만 공유한다.
- dev에서 `workspace`를 `prod`로 둔 채 `envs/dev.tfvars`를 쓰면 prod가 바뀐다. 항상 `terraform workspace show`로 확인한다.

## 8. 알려진 한계

| # | 한계 | 영향 | 비고 |
|---|---|---|---|
| 1 | **ALB → 앱 구간이 HTTP** | VPC 안 평문. 인터넷은 지나지 않는다 | 사용자→CloudFront, CloudFront→ALB, 앱→Redis·RDS는 암호화. 앱에 HTTPS를 붙이려면 인증서 관리가 늘어난다 |
| 2 | **NAT Gateway가 1개(AZ-a)** | AZ-a가 죽으면 Private 서브넷이 외부로 나가지 못한다. LLM·SES 호출 실패, 새 서버가 ECR·SSM에 접근하지 못해 **교체도 실패**할 수 있다. 기존 서버의 사용자 요청 처리는 계속된다 | AZ마다 NAT를 두면 해결되지만 비용이 는다 |
| 3 | Bastion, Monitoring이 단일 EC2 (AZ-a) | 죽어도 서비스에는 영향 없지만 접속·Grafana가 멈춘다 | 핵심 알람은 CloudWatch라 알림은 유지된다 |
| 4 | 단일 리전 | 리전 장애 시 복구 수단이 없다 | RDS 백업 7일, 인프라는 Terraform으로 재생성 가능 |
| 5 | Grafana(3000)가 HTTP | 허용된 개발자 IP에서만 접근되지만 평문이다 | 운영 접속은 IP 제한에 의존 |
| 6 | ALB 비밀 헤더 값이 Terraform state에 평문, 교체 절차 없음 | state 접근 권한이 곧 비밀 접근 권한이다 | S3 백엔드(암호화)로 보관 중. 교체는 `random_password` 재생성으로 가능 |
| 7 | 배포 롤백에 필요한 `autoscaling:CancelInstanceRefresh` 권한이 배포 역할에 없다 | 헬스체크 실패 시 자동 복구 단계가 AccessDenied로 실패할 수 있다 | `github_oidc.tf`에 권한 추가 필요 (미반영) |
| 8 | Instance Refresh가 일시적으로 서버를 늘린다 | 교체 중 서버가 4대까지 늘 수 있다 | `MinHealthy 100 / MaxHealthy 200` 설정 |
| 9 | 앱 기동이 헬스체크 유예(300초)를 넘으면 교체가 반복된다 | prod는 시드가 꺼져 있어 해당 없음. dev는 이 때문에 헬스체크를 `EC2`로 둔다 | 시드를 켠 채 `ELB`를 쓰면 주의 |
| 10 | 카테고리·재료 캐시 TTL이 1시간 | 시드나 DB 직접 수정 후 한 시간 동안 옛 값(빈 목록)이 보일 수 있다 | 캐시 키를 지우면 즉시 반영 |
| 11 | Terraform은 CI 없이 수동 실행 | 코드와 실제 인프라가 어긋날 수 있다 | 머지 후 `plan`으로 차이가 없는지 확인한다 |
| 12 | SES 발송 한도(샌드박스 여부) | 프로덕션 승인 전에는 검증된 주소로만 보낼 수 있다 | 승인 상태에 따라 달라진다 |

## 9. 관련 문서

- [AWS 인프라 선택 근거](aws-인프라): 왜 AWS, EC2, SES, S3+CloudFront, Instance Refresh, Terraform인가
- [Terraform 구성](테라폼-구성): 파일 구성, 변수, 실행 순서
- [Terraform 개념](테라폼-개념)
- [인증·인가](인증.인가): 접속자 IP 기반 횟수 제한
