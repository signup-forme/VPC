# GCP 실습 리소스 정리 및 과금 방지 체크리스트

* **프로젝트 ID:** `vpc-basic`
* **리전 / 존:** `asia-northeast3` / `asia-northeast3-a`
* **정리 완료 일시:** `TODO: YYYY-MM-DD HH:MM KST`

---

## 리소스 정리 점검표 (삭제 확인 후 `[x]`로 변경)

| 순서 | GCP 리소스 (AWS 대응) | 확인 대상 / 명령 | 최종 상태 | 체크 |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **Compute Engine VM** (EC2) | `mission-web-server` (`instances list`) | TODO | [ ] |
| 2 | **Persistent Disk** (EBS) | 미연결 디스크 포함 (`disks list`) | TODO | [ ] |
| 3 | **Static External IP** (EIP) | 예약 주소 0건 (`addresses list`) | TODO | [ ] |
| 4 | **Firewall Rules** (SG) | `mission-allow-http-80`, `mission-allow-ssh-22` (+보너스 443) | TODO | [ ] |
| 5 | **Subnet** (Public Subnet) | `mission-public-subnet` | TODO | [ ] |
| 6 | **Routes / Default IGW** (RTB/IGW) | `mission-vpc` 삭제 시 기본 경로 동시 제거 확인 | TODO | [ ] |
| 7 | **VPC Network** (VPC) | `mission-vpc` 미존재 확인 | TODO | [ ] |
| 8 | **Snapshot / Custom Image** | 잔여 0건 확인 | TODO | [ ] |
| 9 | **Cloud NAT / LB / Cloud SQL** | 미생성 확인 | 미생성 (0건) | [ ] |
| 10 | **IAM 임시 설정** | Impersonation 해제, `mission-operator` SA / `missionInfraRole` 삭제 | TODO | [ ] |
| 11 | **Billing Dashboard** | 콘솔 결제 → 보고서(Reports) 확인 | TODO | [ ] |

* **검증 명령:** `scripts\check-resources.cmd` 실행 결과 캡처 및 Billing 보고서(`docs/screenshots/09_cleanup_billing.png`, 결제 ID/이메일 마스킹 완료) 첨부.