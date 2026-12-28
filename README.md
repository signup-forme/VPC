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

## 2. 기본 설정

### ≡ → VPC 네트워크 → VPC 네트워크

| 항목 | 입력값 |
| --- | --- |
| 이름 | new-vpc |
| 서브넷 생성 모드 | 맞춤설정 |
| 서브넷 | new-subnet-an3 |
| 리전 | asia-northeast3 |
| IP 스택 | IPv4(단일 스택) |
| IPv4 범위 | 10.0.1.0/24 |

> 10.0.0.0 IP 대역은 국제 표준으로 정해진 내부망 전용 IP 대역으로, 실제 IP와 충돌하지 않아 안전합니다.
>
> 10.0.0.0은 기본 주소로, 10.0.1.0(코디세이 제공 예시)은 웹 서버 주소로 사용하고, 이후 서버 주소가 더 필요하면 10.0.2.0 이후로 번호를 키워가면서 확장이 가능합니다.
>
> VM 인스턴스는 10.0.1.2 대역을 부여받았는데, 10.0.1.0은 웹 서버 네트워크 주소이고, 10.0.1.1은 GCP 기본 게이트웨이가 가져가기 때문입니다. C 언어의 포인터를 생각하면 편한데, 어떤 배열 A의 이름은 그 배열의 첫번째 원소의 주소를 가리키는 것과 비슷한 원리입니다.

### ≡ → VPC 네트워크 → 경로

| 항목 | 입력값 |
| --- | --- |
| 이름 | new-route |
| 네트워크 | new-vpc |
| 대상 IP 범위 | 0.0.0.0/0 |
| 우선순위 | 1000 |
| 태그 | public-web |
| 다음 홉 | 기본 인터넷 게이트웨이 |

### ≡ → VPC 네트워크 → 방화벽 → 방화벽 규칙 만들기

#### 1. HTTP 80 허용 규칙

| 항목 | 입력값 |
| --- | --- |
| 이름 | new-firewall-allow-http-80 |
| 네트워크 | new-vpc |
| 우선순위 | 1000 |
| 트래픽 방향 | 인그레스 |
| 일치 시 작업 | 허용 |
| 대상 | 지정된 대상 태그 |
| 대상 태그 | public-web |
| 소스 필터 | IPv4 범위 |
| 소스 IPv4 범위 | 0.0.0.0/0 |
| 프로토콜 및 포트 | 지정된 프로토콜 및 포트 → TCP 80 |

#### 2. SSH 22 허용 규칙(A 기준)

| 항목 | 입력값 |
| --- | --- |
| 이름 | new-firewall-allow-ssh |
| 네트워크 | new-vpc |
| 우선순위 | 1000 |
| 트래픽 방향 | 인그레스 |
| 일치 시 작업 | 허용 |
| 대상 | 지정된 대상 태그 |
| 대상 태그 | public-web |
| 소스 필터 | IPv4 범위 |
| 소스 IPv4 범위 | 35.235.240.0/20 |
| 프로토콜 및 포트 | 지정된 프로토콜 및 포트 → TCP 22 |

> 35.235.240.0/20 IP 대역은 TCP 22를 전달하고 승인하는 Google의 안전한 공식 IP 대역입니다. 0.0.0.0/0 대역은 모든 IP 대역 전체를 의미합니다. 따라서 HTTP 80 포트는 불특정 다수가 접속할 수 있어야 하므로 0.0.0.0/0 대역을, SSH 22 포트는 관리자만 접속할 수 있어야 하므로 35.235.240.0/20 대역을 부여합니다.

### ≡ → VPC 네트워크 → IP 주소

| 항목 | 입력값 |
| --- | --- |
| 이름 | new-ip |
| 네트워크 서비스 등급 | 프리미엄(기본값) |
| IP 버전 | IPv4 |
| 유형 | 지역 |
| 리전 | asia=northeast3 |
| 연결 대상 | VM 생성 전 → 없음 / VM 생성 후 → 해당 VM |

> 34.158.208.33 생성

### ≡ → Compute Engine → VM 인스턴스

#### 1. 머신 구성

| 항목 | 입력값 |
| --- | --- |
| 이름 | lab-virtual-machine |
| 리전 | asia=northeast3 |
| 영역 | asia-northeast3-a |
| 버튼 | 범용 |
| 머신 유형(시리즈) | E2 |
| 머신 유형(머신 유형) | e2-micro |

> e2-micro는 저렴하여 비용 절감에 좋습니다.

#### 2. OS 및 스토리지

| 항목 | 입력값 |
| --- | --- |
| 운영체제 | Ubuntu |
| 버전 | Ubuntu 24.04 LTS (x86/64, amd64) |
| 부팅 디스크 유형 | 표준 영구 디스크 |
| 크기 | 10 |
| 고급 구성 | 인스턴스 삭제 시 부팅 디스크 삭제 |

> 기본값이 Debian이므로 변경 → 공개 이미지 진입 후 수정합니다.
>
> e2-micro는 ARM64를 지원하지 않으므로 ARM64는 선택하면 안 됩니다.
>
> 표준 영구 디스크는 저렴하여 비용 절감에 좋습니다.
>
> 인스턴스 삭제 시 부팅 디스크를 유지하면 크래시가 뜨거나 혼자 헛돌며 비용을 낭비합니다.

#### 3. 데이터 보호

| 항목 | 입력값 |
| --- | --- |
| 백업 | 백업 없음 |

> 저장 비용 발생을 방지합니다.

#### 4. 네트워킹

| 항목 | 입력값 |
| --- | --- |
| 방화벽 | 체크 해제 |
| 네트워크 태그 | public-web |
| 네트워크 인터페이스(네트워크) | new-vpc |
| 네트워크 인터페이스(서브네트워크) | new-subnet-an3 (10.0.1.0/24) |
| 네트워크 인터페이스(IP 스택 유형) | IPv4(단일 스택) |
| 네트워크 인터페이스(기본 내부 IPv4 주소) | 임시(자동) |
| 네트워크 인터페이스(외부 IPv4 주소) | new-ip (34.158.208.33) |

> 방화벽 체크박스는 누르지 않는 게 좋은데, GCP가 임의의 태그를 생성하여 연결하려고 시도하기 때문에 사전에 지정해 둔 public-web 태그와 혼선 및 크래시를 일으킵니다.

#### 5. 모니터링 가능성

| 항목 | 입력값 |
| --- | --- |
| 운영 에이전트 | 체크 해제 |

> 불필요한 로그가 복잡하게 쌓이는 것을 방지합니다.

#### 6. 보안(A 기준)

| 항목 | 입력값 |
| --- | --- |
| ID 및 API 액세스(서비스 계정) | 실습 서비스 계정 |
| ID 및 API 액세스(액세스 범위) | 기본 액세스 허용 |
| 보안 VM | 모두 체크 |
| VM 액세스 관리 | 프로젝트 차원 SSH 키 차단 |

#### 7. 고급

| 항목 | 입력값 |
| --- | --- |
| 라벨 관리 | 라벨 추가 |
| 삭제 방지 | 체크 해제 |

## 3. SSH 접속(A 기준)

≡ → Compute Engine → VM 인스턴스 → SSH 버튼 → 승인

## 4. VM 내부 검증

``` bash
ip -4 addr show
# 리눅스 VM에 연결된 모든 네트워크의 IPv4 주소 목록 / -4는 IPv6 제거

ip route show
# VM이 데이터를 어느 게이트웨이로 내보낼지 → 모든 외부 목적지는 10.0.1.1 대역으로
ip route get 8.8.8.8
# 실제로 구글 DNS 주소인 8.8.8.8로 패킷을 보낼 때 어떤 경로, 어떤 게이트웨이, 어떤 IP를 타고 나갈지

curl -I -sS --max-time 10 https://example.com
# 리눅스 터미널으로부터의 응답 / -I는 응답 헤더만 / -sS는 잡다한 출력은 빼고 에러 메시지만 / 최대 10초만 대기
```

> HTTP/2 200이 뜨면 정상 작동 중

## 5. 웹 서버 설치

- A 방식을 선택했습니다.

``` bash
sudo apt-get update && sudo apt-get install -y nginx

sudo systemctl enable --now nginx
sudo systemctl status nginx --no-pager

sudo ss -tulpn | grep :80

sudo ufw status

sudo mkdir -p /var/www/mission-web

sudo tee /var/www/mission-web/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GCP Web Mission — Online</title>
  <style>
    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #0f172a;
      color: #f1f5f9;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      padding: 20px;
    }
    .box {
      max-width: 640px;
      width: 100%;
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 16px;
      padding: 36px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
    }
    .status {
      display: inline-block;
      background: #064e3b;
      color: #6ee7b7;
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      margin-bottom: 16px;
    }
    h1 { margin: 0 0 12px; font-size: 28px; color: #38bdf8; }
    p { margin: 0 0 20px; color: #cbd5e1; line-height: 1.6; }
    ul {
      list-style: none;
      padding: 0;
      margin: 0 0 24px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 10px;
    }
    li {
      background: #0f172a;
      padding: 12px 14px;
      border-radius: 8px;
      font-size: 14px;
      color: #e2e8f0;
    }
    a {
      display: inline-block;
      background: #38bdf8;
      color: #0f172a;
      text-decoration: none;
      font-weight: 700;
      padding: 10px 18px;
      border-radius: 8px;
    }
  </style>
</head>
<body>
  <div class="box">
    <div class="status">● 200 OK · SERVICE RUNNING</div>
    <h1>Hello Cloud — GCP Mission</h1>
    <p>
      Google Cloud Console에서 직접 설계한 Custom VPC, 태그 격리 인터넷 경로,
      최소 권한 방화벽 및 IAM 커스텀 역할 위에서 동작 중인 Nginx 웹 서비스입니다.
    </p>
    <ul>
      <li><strong>Cloud / Region:</strong> GCP · asia-northeast3</li>
      <li><strong>VPC / Subnet:</strong> mw-lab-vpc · 10.0.1.0/24</li>
      <li><strong>Compute:</strong> e2-micro · Ubuntu 24.04 LTS</li>
      <li><strong>Security:</strong> HTTP(80) · SSH 제한 · IAM 최소권한</li>
    </ul>
    <a href="/health">/health 상태 체크 확인하기 →</a>
  </div>
</body>
</html>
EOF

sudo chown -R root:www-data /var/www/mission-web
sudo chmod 755 /var/www/mission-web
sudo chmod 644 /var/www/mission-web/index.html

sudo tee /etc/nginx/sites-available/mission-web > /dev/null <<'EOF'
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;

    root /var/www/mission-web;
    index index.html;

    server_tokens off;

    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;

    access_log /var/log/nginx/mission-web.access.log;
    error_log  /var/log/nginx/mission-web.error.log warn;

    location / {
        try_files $uri $uri/ =404;
    }

    location = /health {
        access_log off;
        default_type text/plain;
        return 200 "OK\n";
    }

    location ~ /\. {
        deny all;
        return 404;
    }
}
EOF

sudo rm -f /etc/nginx/sites-enabled/default
sudo ln -sf /etc/nginx/sites-available/mission-web /etc/nginx/sites-enabled/mission-web

sudo nginx -t && sudo systemctl reload nginx
```

## 6. 웹 서버 검증

### 1. 내부 검증

https://github.com/signup-forme/VPC/blob/main/screenshots/5.png

``` bash
curl -i http://localhost | head -n 15 # HTTP/1.1 200 OK
echo "---"
curl -i http://localhost/health # HTTP/1.1 200 OK / OK
echo "---"
curl -I -sS https://example.com | head -n 5 # HTTP/2 200
```

### 2. 외부 검증(A 기준)

https://github.com/signup-forme/VPC/blob/main/screenshots/6.png

``` bash
http://34.158.208.33
```

## 7. 다이어그램

<img width="2314" height="1050" alt="gemini-mermaid" src="https://github.com/user-attachments/assets/ed8c5dc4-e320-4644-884f-6db537e7101d" />
