# 내가 만든 웹사이트를 인터넷에 올려 누구나 쓰게 하기

## 1. 시작하기에 앞서 (AWS → GCP)

- 미션 원문은 AWS 기준으로 작성되었으나, 개인적 사정으로 인해 사측에 문의한 결과, Multipass는 불가능하지만 Google Cloud Platform 사용이 가능하다는 답변을 얻었습니다.
- 이에 AWS가 아닌 GCP로 미션을 진행한 점 양해 부탁드립니다.

- AWS ↔ GCP 간 대응 인자는 다음과 같습니다.

| AWS 인자 | GCP 인자 | 비고 |
| --- | --- | --- |
| Region(ap-northeast-2) | 리전(asia-northeast3) | a, b, c 3개가 있는데 무난하게 a 선택 |
| VPC(Virtual Private Cloud) | VPC 네트워크(new-vpc) | - |
| Public Subnet | 새 서브넷(new-subnet-an3) | 10.0.1.0/24 할당(이건 추후 설명) |
| Internet Gateway | Default Internet Gateway(AWS와 달리 GCP에는 기본 내장 인자) | 생성 시 자동 생성, 삭제 시 자동 삭제 |
| Route Table | 경로(new-route)| 0.0.0.0/0 = 모든 IP 대역 |
| Security Group | 방화벽(new-firewall) | http 80 포트 & ssh 22 포트 허용 |
| EC2(Elastic Compute Cloud) | VM 인스턴스 | 저렴한 e2-micro 사용 |
| EBS(Elastic Block Store) | 영구 디스크(표준 영구 디스크) | 저렴한 표준 영구 디스크 사용 |
| Elastic IP | IP 주소(new-ip) | 외부 IP 34.158.208.33 할당 |

## 2. 웹 서비스 외부 접속 방식

- A 방식을 선택했습니다.
