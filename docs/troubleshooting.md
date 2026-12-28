# 트러블슈팅

2가지 접근 거부 사례

## 사례 1 : SSH 무한 로딩 현상
| 항목 | 내용 |
| :--- | :--- |
| **현상** | GCP 내 SSH 터미널에 접속 시 무한 로딩 현상 발생(https://github.com/signup-forme/VPC/blob/main/screenshots/t1-2.png) |
| **원인 가설** | 구글 공인 IP가 아닌 외부 IP로 진입을 시도해 방화벽에 의한 차단 발생 |
| **검증** | 방화벽 섹션에서 SSH 허용 IP 주소를 `35.235.240.0/20` 이외의 타 IP로 교체(https://github.com/signup-forme/VPC/blob/main/screenshots/t1-1.png) |
| **조치** | 로그에서 방화벽 차단으로 인한 `DENIED` 확인, IP 원상태로 복구(https://github.com/signup-forme/VPC/blob/main/screenshots/t1-3.png) |
| **결과** | SSH 정상 접속 |
| **재발 방지** | IP 무단 변경 X |

## 사례 2 : 방화벽 대상 태그 오타

| 항목 | 내용 |
| :--- | :--- |
| **현상** | 사이트가 제시간에 응답을 받지 못하는 ERR_CONNECTION_TIMED_OUT 발생(https://github.com/signup-forme/VPC/blob/main/screenshots/t2-2.png) |
| **원인 가설** | 방화벽 내 대상 태그 오타 |
| **검증** | 방화벽 섹션에서 대상 태그를 `public-web`에서 `public-wev`로 교체(https://github.com/signup-forme/VPC/blob/main/screenshots/t2-1.png) |
| **조치** | 로그에서 방화벽 차단으로 인한 `DENIED` 확인, 대상 태그 원상태로 복구(https://github.com/signup-forme/VPC/blob/main/screenshots/t2-4.png / https://github.com/signup-forme/VPC/blob/main/screenshots/t2-5.png) |
| **결과** | 사이트 정상 접속(https://github.com/signup-forme/VPC/blob/main/screenshots/t2-6.png) |
| **재발 방지** | 대상 태그 오타 주의 |

## 보조 계정 최소 권한 정책 정상 작동

https://github.com/signup-forme/VPC/blob/main/screenshots/t3.png
