# 웹 서비스 클라우드 인프라 구축 및 외부 접속 검증 (GCP)

격리된 Custom VPC, Public Subnet, 기본 인터넷 게이트웨이/경로, 최소권한 방화벽 규칙, 최소권한 IAM 커스텀 역할을 직접 설계하고 Compute Engine 가상 서버에 Nginx 웹 서버를 배포하여 외부 접속을 검증한 프로젝트입니다.

---

## 1. 플랫폼 선정 배경 (AWS → GCP)

- 미션 원문은 AWS 기준으로 작성되었으나, 사측 안내에 따라 타 클라우드 플랫폼 사용이 허용되었습니다.
- 초기 검토한 로컬 가상화 도구(Multipass)는 Root 계정 사용으로 인해 최소권한 및 클라우드 환경 취지에 부적합하다는 피드백을 받아 제외하고, **퍼실리레이터 안내에 따라 Google Cloud Platform(GCP)**을 채택했습니다.
- 모든 AWS 요구사항을 아래 표와 같이 GCP 리소스에 1:1 매핑하여 구현했습니다.

| 미션 원문 (AWS) | GCP 구현 리소스 | 설정 값 |
| :--- | :--- | :--- |
| Region (`ap-northeast-2`) | `asia-northeast3` (서울) | Zone: `asia-northeast3-a` |
| VPC | Custom VPC (`mission-vpc`) | `subnet-mode=custom`, 지역 동적 라우팅 |
| Public Subnet | `mission-public-subnet` | `10.0.1.0/24` (가용 IP 252개) |
| IGW & Route Table | `default-internet-gateway` & Routes | `0.0.0.0/0` → `default-internet-gateway` (Priority 1000) |
| Security Group | VPC Firewall Rules (`tag: web-server`) | `tcp:80` (`0.0.0.0/0`), `tcp:22` (`MY_PUBLIC_IP_MASKED/32`) |
| EC2 Instance | Compute Engine (`mission-web-server`) | `e2-micro`, Ubuntu 24.04 LTS, 임시 외부 IP |
| EBS (8~10GiB) | Persistent Disk | `10GB`, `pd-standard`, `autoDelete: true` |
| Elastic IP | Static External IP | 미할당 (임시 Ephemeral IP만 사용) |
| IAM 최소권한 | Custom Role (`missionInfraRole`) | Compute/VPC/Firewall 한정, Storage/SQL/IAM/Owner 배제 |

---

## 2. 프로젝트 디렉터리 구조

```text
Google Cloud Platform/
├── .gitignore
├── README.md
├── docs/
│   ├── architecture.png            # (또는 architecture.pdf)
│   ├── troubleshooting.md
│   ├── cleanup-checklist.md
│   └── screenshots/
│       ├── 01_vpc_subnet_route.png
│       ├── 02_firewall_rules.png
│       ├── 03_iam_least_priv.png
│       ├── 04_ssh_and_curl_local.png
│       ├── 05_external_browser.png
│       ├── 06_external_curl.png
│       └── 09_cleanup_billing.png
└── scripts/
    ├── mission-iam-role.yaml
    ├── setup-nginx.sh
    └── check-resources.cmd
```

---

## 3. 외부 접속 검증 결과 (요구사항 4-5)

- **선택한 검증 방식:** **(B) `GET http://외부IP/health` 호출** (추가로 방식 A 브라우저 메인 페이지 접속도 확인)
- **프로젝트 ID:** `vpc-basic`
- **접속 주소:** `http://TODO_VM_EXTERNAL_IP/health` *(실습 시 할당된 임시 외부 IP 입력; 실습 종료 후 VM 삭제 완료로 현재 접속 불가)*

### 검증 결과 로그 (실습 완료 후 실제 출력으로 교체)

```text
$ curl.exe -i http://TODO_VM_EXTERNAL_IP/health
HTTP/1.1 200 OK
Server: nginx
Date: TODO_DATE
Content-Type: text/plain
Content-Length: 3
Connection: keep-alive

OK
```

### 증빙 스크린샷

- VPC / Subnet / Routes (`0.0.0.0/0`): `docs/screenshots/01_vpc_subnet_route.png`
- 방화벽 규칙 최소권한 설정: `docs/screenshots/02_firewall_rules.png`
- IAM 최소권한 역할 및 `PERMISSION_DENIED` 검증: `docs/screenshots/03_iam_least_priv.png`
- VSCode SSH 접속 및 VM 내부 검증 (`example.com`, `localhost`): `docs/screenshots/04_ssh_and_curl_local.png`
- 외부 접속 브라우저 화면: `docs/screenshots/05_external_browser.png`
- 외부 접속 `curl.exe -i /health` 화면: `docs/screenshots/06_external_curl.png`
- 리소스 정리 및 Billing 화면: `docs/screenshots/09_cleanup_billing.png`

---

## 4. 보안 및 운영 추적 원칙

- **네트워크/방화벽 최소화:** `0.0.0.0/0`에 대한 전체 포트(`0-65535`) 허용 규칙을 생성하지 않았으며, HTTP(80)만 전체 허용하고 SSH(22)는 학습자 공인 IP 단일 주소(`/32`)만 허용했습니다.
- **IAM 최소권한:** 프로젝트 Owner/Editor 대신 `missionInfraRole`만 부여한 전용 서비스 계정(`mission-operator`)으로 Impersonation 작업했으며, API가 활성화된 Cloud Storage 및 IAM 정책 조회가 `PERMISSION_DENIED`로 차단됨을 검증했습니다. VM 자체에도 서비스 계정을 부착하지 않았습니다(`--no-service-account`).
- **리소스 추적 기준:** 이름 접두어(`mission-`)와 라벨(`env=mission`, `project=web-infra`, `cleanup=required`)로 식별하고, `docs/cleanup-checklist.md`를 기준으로 의존성 역순 삭제했습니다.

---

## 5. 관련 문서

- 아키텍처 다이어그램: `docs/architecture.png`
- 트러블슈팅 보고서: `docs/troubleshooting.md`
- 리소스 정리 체크리스트: `docs/cleanup-checklist.md`