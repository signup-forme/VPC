# 트러블슈팅 보고서

실습 중 발생한 문제 상황을 **증상 → 가설 → 검증 → 조치 → 결과 → 재발방지** 순서로 분석·해결한 기록입니다.

---

## 사례 1: Windows PowerShell `gcloud` 실행 차단 (`PSSecurityException`)

| 항목 | 내용 |
| :--- | :--- |
| **증상 (Symptom)** | `where.exe gcloud`로 경로가 확인되지만, PowerShell에서 `gcloud --version` 실행 시 `gcloud.ps1 파일을 로드할 수 없습니다` (`PSSecurityException`, `UnauthorizedAccess`) 오류 발생. |
| **원인 가설 (Hypothesis)** | 1) SDK 설치 손상 또는 PATH 누락. 2) PowerShell 기본 실행 정책(`Restricted`)이 `gcloud.cmd`보다 우선 실행되는 `gcloud.ps1` 스크립트를 차단함. |
| **검증 (Verification)** | 1) `where.exe gcloud`에서 `C:\Program Files (x86)\Google\Cloud SDK\google-cloud-sdk\bin\gcloud.cmd` 확인 (가설 1 기각). 2) `gcloud.cmd --version` 실행 시 `Google Cloud SDK 596.0.2` 정상 출력 확인 (가설 2 채택). |
| **조치 (Action)** | 실행 정책을 완화하지 않고, PowerShell에서 `gcloud.cmd`로 직접 호출하도록 작업 규칙을 통일함. |
| **결과 (Result)** | 보안 정책(`Restricted`)을 유지한 상태로 인증·프로젝트 설정·API 활성화 및 이후 인프라 작업을 모두 정상 수행함. |
| **재발 방지 (Prevention)** | Windows 환경 가이드 및 `scripts/check-resources.cmd`에 `gcloud.cmd` 사용을 명시함. |

---

## 사례 2: `vpc-basic` 인프라·권한·네트워크 실습 중 발생 오류 (실습 후 실제 내용으로 작성)

| 항목 | 내용 |
| :--- | :--- |
| **증상 (Symptom)** | TODO: 실제 발생한 증상 및 에러 원문 입력 (예: `PERMISSION_DENIED`, HTTP 80 타임아웃, SSH 접속 실패 등) |
| **원인 가설 (Hypothesis)** | TODO: 가능한 원인 2개 이상 기록 |
| **검증 (Verification)** | TODO: `routes list`, `firewall-rules list`, `describe`, `systemctl status nginx`, `ss -tulpn`, 로그 등 확인 결과 기록 |
| **조치 (Action)** | TODO: 적용한 명령어 또는 설정 변경 내용 기록 |
| **결과 (Result)** | TODO: 재검증 성공 로그 기록 |
| **재발 방지 (Prevention)** | TODO: 체크리스트/스크립트 보완 방안 기록 |