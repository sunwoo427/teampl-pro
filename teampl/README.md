# Teampl 개발 가이드

[← 프로젝트 소개와 핵심 구현](../README.md) · [로컬 실행](#로컬-실행) · [환경 변수](#환경-변수) · [폴더 구조](#폴더-구조) · [운영 빌드](#운영-빌드)

## 로컬 실행

Docker와 Docker Compose를 준비한 뒤 아래 명령으로 저장소를 내려받습니다.

```bash
git clone https://github.com/sunwoo427/teampl-pro.git
cd teampl-pro/teampl
```

1. [docker-compose.yml](docker-compose.yml)과 같은 폴더에 `.env` 파일을 만듭니다. 클론한 위치를 기준으로 `teampl-pro/teampl/.env`입니다.
2. 아래 [환경 변수](#환경-변수)를 참고해 인증 키와 사용할 외부 서비스의 값을 입력합니다.
3. 같은 폴더에서 실행합니다.

```bash
docker compose up --build
```

| 서비스 | 개발 환경 주소 |
| --- | --- |
| React · Vite | [localhost:5173](http://localhost:5173) |
| Express API | [localhost:8080/api](http://localhost:8080/api) |
| PostgreSQL | `localhost:5432` |

백엔드 컨테이너는 시작할 때 Prisma 클라이언트 생성, 스키마 동기화, [시드 데이터](teampl-back/prisma/seed.js) 등록을 순서대로 실행합니다. 데이터베이스 준비 전에 백엔드가 종료되면 `docker compose logs backend`로 원인을 확인하고 DB가 준비된 뒤 `docker compose up backend`로 다시 시작합니다.

종료할 때는 같은 폴더에서 `docker compose down`을 실행합니다.

## 환경 변수

Compose가 `.env`의 값을 읽어 컨테이너에 전달합니다. 실제 키와 비밀번호는 저장소에 커밋하지 않습니다.

| 용도 | 변수 | 설정 안내 |
| --- | --- | --- |
| 인증 | `JWT_SECRET` | 환경마다 별도의 임의 서명 키 사용 |
| 데이터베이스 | `DB_USER`, `DB_PASSWORD`, `DB_NAME` | 개발용 기본값 변경 시 지정 |
| AI | `OPENAI_API_KEY` | 서버 초기화 및 과제 분할·보고서 평가 |
| 이메일 | `EMAIL_USER`, `EMAIL_PASS` | 가입 인증 및 비밀번호 재설정 |
| Microsoft 로그인 | `MS_CLIENT_ID`, `MS_CLIENT_SECRET`, `MS_REDIRECT_URI` | OAuth 앱 설정 |
| 파일 업로드 | `KT_CLOUD_ENDPOINT`, `KT_CLOUD_REGION`, `KT_CLOUD_BUCKET`, `KT_CLOUD_ACCESS_KEY`, `KT_CLOUD_SECRET_KEY` | 공유 드라이브 및 과제 산출물 |
| 웹 푸시 | `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` | 운영 Compose에서 전달 |

개발용 Compose는 `DATABASE_URL`을 DB 설정값으로 조합하고 `FRONTEND_URL`을 `http://localhost:5173`으로 지정합니다. 개발 구성에는 TLS 인증서 검증을 끄는 설정과 테스트 계정이 포함되므로 로컬 개발에만 사용합니다.

## 폴더 구조

```text
teampl-pro/
├── README.md                    프로젝트 소개
└── teampl/                      Compose 실행 위치
    ├── docs/                    README 배너
    ├── teampl/src/app/          React 프론트엔드
    │   ├── api/                 HTTP 클라이언트
    │   ├── components/          공통 UI
    │   ├── context/             인증, 채팅, 통화 상태
    │   └── pages/               라우트별 화면
    ├── teampl-back/
    │   ├── prisma/              스키마와 시드 데이터
    │   └── src/
    │       ├── modules/         기능별 API와 서비스
    │       ├── middlewares/     인증, 검증, 오류 처리
    │       └── main.ts          Express 및 Socket.IO 진입점
    ├── docker-compose.yml
    └── docker-compose.prod.yml
```

## 운영 빌드

[프론트엔드 Dockerfile](teampl/Dockerfile.prod)은 React를 빌드한 뒤 Nginx 이미지에 정적 파일과 설정을 복사합니다. [운영 Compose](docker-compose.prod.yml)는 호스트의 5173번 포트를 Nginx의 80번 포트에 연결합니다.

> [!IMPORTANT]
> `nginx.conf`는 Git에서 제외되어 있습니다. 새로 클론했다면 Compose 실행 위치에서 `teampl/nginx.conf`를 먼저 준비하세요.

<details>
<summary><strong>Nginx 설정 예시 보기</strong></summary>

```nginx
server {
    listen 80;
    server_name _;
    client_max_body_size 100M;

    # 프론트엔드 정적 파일 서빙
    location / {
        root   /usr/share/nginx/html;
        index  index.html index.htm;
        try_files $uri $uri/ /index.html;
    }

    # API 요청을 백엔드로 프록시 (CORS 우회 및 포트 단일화)
    location /api/ {
        proxy_pass http://backend:8080/api/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_cache_bypass $http_upgrade;
    }

    # Socket.io 요청을 백엔드로 프록시
    location /socket.io/ {
        proxy_pass http://backend:8080/socket.io/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

</details>

외부에 공개하기 전에 운영 Compose의 `FRONTEND_URL`과 DB 접속 정보를 배포 환경에 맞게 변경하고, DB 포트 공개 범위와 HTTPS 설정을 확인하세요.

```bash
docker compose -f docker-compose.prod.yml up --build -d
```
