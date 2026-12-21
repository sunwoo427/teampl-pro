![Teampl — 기획부터 팀원 검토와 완료까지](teampl/docs/teampl.svg)

<h1 align="center">Teampl · 대학 팀 프로젝트 협업 플랫폼</h1>

<p align="center">
  AI가 제안한 업무를 칸반 보드에서 나누고, 팀원이 승인한 산출물을 공유 드라이브에 모읍니다.
</p>

<p align="center">
  <img alt="React 18" src="https://img.shields.io/badge/React_18-172033?logo=react">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-34783E?logo=nodedotjs&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-0969DA?logo=docker&logoColor=white">
</p>

<p align="center">
  <a href="#사용-흐름">사용 흐름</a> ·
  <a href="#핵심-구현">핵심 구현</a> ·
  <a href="#아키텍처">아키텍처</a> ·
  <a href="teampl/README.md">실행 가이드</a> ·
  <a href="#기여자">기여자</a>
</p>

## 사용 흐름

팀 과제에서 발표 자료를 맡은 사람이 채팅방에 파일을 올렸습니다. 팀원들은 어느 버전을 검토했는지, 최종본을 어디에 저장했는지 다시 대화를 뒤져야 합니다. Teampl에서는 **과제 카드에 파일을 제출하고, 승인된 파일을 자료실에서 바로 찾을 수 있습니다.**

| 단계 | 팀원이 하는 일 | Teampl에서 확인하는 내용 |
| :--- | :--- | :--- |
| **01 기획** | 주제와 팀 규모를 입력합니다. | AI가 제안한 프로젝트 단계와 세부 업무 |
| **02 진행** | 담당자와 마감일을 정하고 작업 상태를 옮깁니다. | 칸반 보드, 과제별 댓글, 마감 3일 전·1일 전 알림 |
| **03 검토** | 과제에 산출물을 제출하고 팀원이 검토합니다. | 파일별 제출 내역과 과제 승인 현황 |
| **04 완료** | 팀이 승인한 결과물을 모아 최종 보고서를 작성합니다. | 공유 드라이브의 산출물과 AI의 보고서 평가 |

## 핵심 구현

### 과제 승인과 파일 보관

활성 팀원이 5명인 프로젝트라면 **3명이 승인할 때** 과제가 완료됩니다. 서버는 활성 팀원 수의 절반을 올림해 필요한 승인 수를 계산하고, 같은 팀원의 중복 승인을 막습니다.

```mermaid
flowchart LR
    A[산출물 제출] --> B[검토 중]
    B --> C{승인 수 충족}
    C -->|아니요| B
    C -->|예| D[완료 시각 기록]
    D --> E[자료실에 자동 등록]
```

자료실에는 기존 파일 URL을 재사용하고 파일명 앞에 과제명을 붙입니다. 예를 들어 ‘발표 자료’ 과제에 제출한 `최종.pdf`는 `[발표 자료] 최종.pdf`로 표시됩니다.

[칸반 보드](teampl/teampl/src/app/pages/Tasks.tsx) · [승인 및 자료실 등록](teampl/teampl-back/src/modules/tasks/tasks.service.ts) · [데이터 모델](teampl/teampl-back/prisma/schema.prisma)

### AI 업무 분배와 보고서 평가

프로젝트 기획 시 GPT-4o가 주제와 팀 규모에 맞춰 단계와 과제를 제안합니다. 서버는 응답을 JSON으로 읽고 각 과제의 마감일을 프로젝트 마감일에 맞춥니다. 최종 보고서를 제출하면 GPT-4o-mini가 초기 목표와 보고서를 비교해 100점 만점의 점수와 강점, 약점, 총평을 제공합니다.

[프로젝트 기획 및 평가](teampl/teampl-back/src/modules/projects/projects.service.ts) · [개별 업무 분할](teampl/teampl-back/src/modules/ai/ai.service.ts)

### 실시간 채팅과 통화

Socket.IO로 프로젝트 채팅과 1:1 메시지, 입력 중 상태를 전달합니다. 음성·영상 통화에서는 같은 소켓 연결로 통화 요청과 연결 정보를 교환하고, 브라우저 간 미디어 전송은 WebRTC가 담당합니다.

[채팅 화면](teampl/teampl/src/app/pages/Chat.tsx) · [통화 상태 관리](teampl/teampl/src/app/context/CallContext.tsx) · [시그널링 서버](teampl/teampl-back/src/main.ts)

## 아키텍처

운영 환경에서 Nginx는 React 빌드 파일을 제공하고 API 요청과 실시간 연결을 백엔드로 전달합니다.

```mermaid
flowchart TB
    U["브라우저 · React"] <-->|HTTP / WebSocket| N["Nginx"]
    N -->|/api| A["Express · REST API"]
    N <-->|/socket.io| S["Socket.IO · 채팅 및 통화 연결"]
    A --> P["Prisma · PostgreSQL"]
    S --> P
    A --> O["OpenAI · 기획 및 평가"]
    A --> K["KT Cloud · 파일 저장"]
    C["node-cron · 마감 알림"] --> P
```

| 영역 | 기술 |
| --- | --- |
| 화면 및 상호작용 | React 18, TypeScript, Vite, React Router, Tailwind CSS, MUI, Radix UI, React DnD |
| 서버 및 인증 | Node.js, Express 5, JWT, bcryptjs, Nodemailer |
| 실시간 협업 및 알림 | Socket.IO, WebRTC, node-cron, Web Push |
| 데이터 및 파일 | PostgreSQL 15, Prisma ORM, KT Cloud Object Storage, AWS SDK for S3 |
| 실행 및 배포 | Docker Compose, Nginx |

<details>
<summary><strong>추가 기능과 관련 코드</strong></summary>

- [투표](teampl/teampl/src/app/pages/Vote.tsx)에서 익명 투표와 복수 선택으로 팀 의견을 모읍니다.
- [캘린더](teampl/teampl/src/app/pages/Calendar.tsx)에서 팀 일정을 관리하고 [예약 작업](teampl/teampl-back/src/modules/cron/cron.service.ts)으로 마감 알림을 보냅니다.
- [공유 드라이브](teampl/teampl-back/src/modules/drive/drive.service.ts)에서 폴더별로 자료를 정리합니다.
- [인증 모듈](teampl/teampl-back/src/modules/auth)에서 회원가입과 비밀번호 재설정에 이메일 인증을 사용합니다.

</details>

## 기여자

| [![philip107-jo](https://github.com/philip107-jo.png?size=80)](https://github.com/philip107-jo) | [![sunwoo427](https://github.com/sunwoo427.png?size=80)](https://github.com/sunwoo427) | [![ssh09140-bot](https://github.com/ssh09140-bot.png?size=80)](https://github.com/ssh09140-bot) |
| :---: | :---: | :---: |
| [philip107-jo](https://github.com/philip107-jo) | [sunwoo427](https://github.com/sunwoo427) | [ssh09140-bot](https://github.com/ssh09140-bot) |

[개발 환경 설정 및 배포 가이드 →](teampl/README.md)
