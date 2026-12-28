<!-- ===================== HEADER ===================== -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:000d24,50:1b2a5a,100:6b5bd6&height=230&section=header&text=MAJU&fontSize=78&fontColor=ffffff&fontAlignY=38&desc=마주%20볼수록%20서로의%20색이%20물든다&descSize=20&descAlignY=60&animation=fadeIn" width="100%" />

### 🌌 마주하고 싶은 그 사람과, 다시 이야기하다

성격·말투·관계·추억을 담아 **그 사람처럼 대화하는 AI 페르소나 서비스**

<br/>

[![Service](https://img.shields.io/badge/🌐_서비스_바로가기-majuhada.xyz-6b5bd6?style=for-the-badge)](https://majuhada.xyz)
&nbsp;
[![Backend](https://img.shields.io/badge/Backend-MAJU__back-000d24?style=for-the-badge&logo=github)](https://github.com/Kosta-Final-1/MAJU_back)
&nbsp;
[![Frontend](https://img.shields.io/badge/Frontend-MAJU__front-000d24?style=for-the-badge&logo=github)](https://github.com/Kosta-Final-1/MAJU_front)
&nbsp;
[![Notion](https://img.shields.io/badge/Notion-프로젝트_문서-000000?style=for-the-badge&logo=notion)](https://app.notion.com/p/KOSTA-FINAL-1-cde09a43472e8398a2f601a85b750b56)

</div>

<br/>

## 📌 1. 프로젝트 개요

| 항목 | 내용 |
|:---:|---|
| **프로젝트명** | MAJU (마주하다) |
| **개발 기간** | 2026.11.17 ~ 2026.12.28 |
| **플랫폼** | Web · PWA (홈 화면 설치, iOS 푸시 지원) |
| **배포** | https://majuhada.xyz |
| **팀** | KOSTA 파이널 프로젝트 1조 · 5명 |

<br/>

## 💫 2. 프로젝트 소개

**MAJU**는 사용자가 마주하고 싶은 사람을 직접 만들고, 그 사람의 **성격·말투·관계·추억**을 반영한 AI 페르소나와 대화하는 서비스입니다.

- 💬 **카카오톡 대화를 가져오면** 그 사람의 말투를 분석해 페르소나에 입힙니다.
- 🧠 모든 대화를 LLM에 계속 붙이지 않고, **최근 대화 + 질문과 관련된 과거 대화**만 벡터 검색으로 골라 문맥을 만듭니다.
- 📅 생일·기념일 같은 **기억일**을 남기면, 그날 페르소나가 **먼저 말을 걸어옵니다 (선톡 푸시)**.
- 🌠 밤하늘과 우주를 모티프로 한 WebGL 3D 화면에서 페르소나를 "마주"합니다.

<br/>

## 🎯 3. 프로젝트 목표

- 그리운 사람, 소중한 사람과의 대화를 **그 사람다운 말투와 기억**으로 이어갈 수 있는 경험 제공
- 긴 대화에서도 **비용과 응답 속도를 지키는 문맥 구성** (pgvector 기반 대화 묶음 검색)
- 실제 운영 환경 배포와 **CI/CD · 모니터링 · 부하 테스트**까지 갖춘 서비스 완성

<br/>

## ✨ 4. 주요 기능

<table>
<tr>
<td width="50%" valign="top">

### 🧑‍🤝‍🧑 페르소나 만들기
- 이름 · 호칭 · 관계 · 성격 칩 선택 / 직접 입력
- 말투와 "어떤 사람인가요" 배경 설정
- **카카오톡 CSV 업로드 → 말투 분석**
- 단계별 초안 저장, 이어 만들기
- 대화체 미리보기 후 활성화

</td>
<td width="50%" valign="top">

### 💬 페르소나와 대화
- 1:1 채팅방, 메시지 전송 · 삭제 · 재시도 · 검색
- 답장 후보 생성과 선택
- 최근 대화 + 관련 과거 대화를 묶은 **RAG 문맥**
- 읽음 처리, 말풍선 피드백
- 채팅 배경 변경

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📅 기억일 · 추억 앨범
- 그 사람의 날 / 나의 날 등록
- 기억일에 페르소나가 먼저 보내는 **선톡 푸시**
- 사진과 함께 남기는 추억 앨범

</td>
<td width="50%" valign="top">

### 🔔 알림 · 💳 구독
- Firebase FCM 웹 푸시 (PWA · iOS 홈 화면 앱)
- 토스페이먼츠 카드 등록 · 정기 구독
- 결제 내역 · 영수증, 7일 이내 환불

</td>
</tr>
</table>

**기타 공통 기능**
- 회원가입 · 이메일 인증 · 비밀번호 재설정, 회원 탈퇴 후 재가입
- JWT + Redis 로그인 세션 (회원당 활성 세션 1개)
- 이미지 업로드 · 페르소나 프로필 사진

<br/>

## 👥 5. 팀원 소개

| 이름 | GitHub | 역할 | 담당 업무 |
|:---:|:---:|:---:|---|
| **오태호** | `apiod` | Fullstack | 인증 · 회원 · 이메일 인증 · 이미지, JWT/Redis 로그인 세션, 회원 · 로그인 화면 |
| **남경은** | `genNam` | Fullstack | 페르소나 · 기억일 · 구독/결제(토스페이먼츠) · 카카오톡 말투 분석, 페르소나 · 3D 화면 |
| **이금배** | `Geumbae` | Fullstack | 알림 · FCM 푸시 · 선톡, CI/CD(GitHub Actions → EC2), 푸시 화면 |
| **정형진** | `vincecater1030` | Backend | 채팅 API · 대화용 LLM 연동 |
| **주효성** | `joohyosung` | Fullstack | 대화 문맥 구성(RAG) · 대화 묶음 벡터 갱신 · 임베딩 서버(FastAPI), 모니터링, 페르소나 · 채팅 화면 |

<br/>

## 🛠 6. 기술 스택

### 🎨 Frontend

| 구분 | 기술 |
|:---:|---|
| **Framework** | ![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) |
| **Language** | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| **Styling** | ![CSS Modules](https://img.shields.io/badge/CSS_Modules-000000?style=flat-square&logo=cssmodules&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white) |
| **Routing** | ![React Router](https://img.shields.io/badge/React_Router_7-CA4245?style=flat-square&logo=reactrouter&logoColor=white) |
| **State Management** | ![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white) |
| **HTTP Client** | ![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white) |
| **Push / PWA** | ![Firebase](https://img.shields.io/badge/Firebase_FCM-FFCA28?style=flat-square&logo=firebase&logoColor=black) ![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white) |

### ⚙️ Backend

| 구분 | 기술 |
|:---:|---|
| **Framework** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.2-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) |
| **Language** | ![Java](https://img.shields.io/badge/Java_21-007396?style=flat-square&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **Database** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis_8.2-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **ORM** | ![JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square&logo=hibernate&logoColor=white) ![QueryDSL](https://img.shields.io/badge/QueryDSL-0769AD?style=flat-square) |
| **AI / LLM** | ![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=flat-square&logo=spring&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama_bge--m3-000000?style=flat-square&logo=ollama&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) |
| **Authentication** | ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) OAuth2 Resource Server + Redis 세션 |
| **Payment / Mail** | ![Toss](https://img.shields.io/badge/Toss_Payments-0064FF?style=flat-square&logo=toss&logoColor=white) Spring Mail |
| **Build Tool** | ![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white) |
| **API Test** | ![Bruno](https://img.shields.io/badge/Bruno-F4AA41?style=flat-square&logo=bruno&logoColor=black) |

### ☁️ DevOps / Infrastructure

| 구분 | 기술 |
|:---:|---|
| **Cloud** | ![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white) ![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white) |
| **Container** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GHCR](https://img.shields.io/badge/GHCR-181717?style=flat-square&logo=github&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) |
| **CI/CD** | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |
| **Monitoring** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white) |
| **Collaboration** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white) ![CodeRabbit](https://img.shields.io/badge/CodeRabbit-FF570A?style=flat-square) |

<br/>

## 🏗 시스템 아키텍처

```mermaid
flowchart LR
    U["👤 사용자<br/>Web · PWA"] -->|HTTPS| N["Nginx<br/>React 정적 파일"]
    N -->|/api| B["Spring Boot<br/>MAJU_back"]

    subgraph EC2["☁️ AWS EC2 (Docker)"]
        N
        B
        E["Embedding Server<br/>FastAPI"]
        R[("Redis<br/>로그인 세션")]
    end

    B --> R
    B -->|RestClient| E
    B --> D[("PostgreSQL<br/>+ pgvector")]
    B -->|Spring AI| L["💬 대화 LLM"]
    E -.->|Tailscale| O["🖥 서버 PC<br/>Ollama bge-m3"]
    B --> F["Firebase FCM"]
    B --> T["Toss Payments"]

    GA["GitHub Actions"] -->|이미지 빌드 · GHCR| EC2
    P["Prometheus · Grafana"] -.->|지표 수집| B
```

### 🧠 대화 문맥 구성 방식

```mermaid
flowchart LR
    Q["사용자 메시지"] --> C["최근 대화"]
    Q --> V["질문 임베딩<br/>(bge-m3, 1024차원)"]
    V --> S["pgvector 코사인 검색<br/>관련 대화 묶음"]
    C --> M["문맥 조립<br/>+ 페르소나 설정"]
    S --> M
    M --> LLM["LLM 답장 생성"]
```

<br/>

## 📚 7. 문서 자료

> 기획 · 설계 문서는 팀 [Notion](https://app.notion.com/p/KOSTA-FINAL-1-cde09a43472e8398a2f601a85b750b56)에 모아 두었습니다.

| 문서 | 링크 |
|---|---|
| 📝 프로젝트 기획서 | [Notion](https://app.notion.com/p/KOSTA-FINAL-1-cde09a43472e8398a2f601a85b750b56) |
| 📋 요구사항 명세서 | [Notion](https://app.notion.com/p/KOSTA-FINAL-1-cde09a43472e8398a2f601a85b750b56) |
| 🗂 ERD | [Notion](https://app.notion.com/p/KOSTA-FINAL-1-cde09a43472e8398a2f601a85b750b56) |
| 🔌 API 명세서 | [API 작성 양식](https://github.com/Kosta-Final-1/MAJU_back/blob/main/docs/api-spec-format.md) · [Bruno 컬렉션](https://github.com/Kosta-Final-1/MAJU_back/tree/main/docs/bruno) |
| 🖼 화면 설계서 | [Notion](https://app.notion.com/p/KOSTA-FINAL-1-cde09a43472e8398a2f601a85b750b56) |
| 🧑‍💻 BE 코드 컨벤션 | [be-code-convention.md](https://github.com/Kosta-Final-1/MAJU_back/blob/main/docs/be-code-convention.md) |
| 🧑‍🎨 FE 코드 컨벤션 | [fe-code-convention.md](https://github.com/Kosta-Final-1/MAJU_front/blob/main/docs/fe-code-convention.md) |
| 📈 모니터링 | [monitoring/README.md](https://github.com/Kosta-Final-1/MAJU_back/blob/main/monitoring/README.md) |

<br/>

## 🚀 8. 실행 가이드

### 사전 요구사항

| 구분 | 버전 |
|---|---|
| Backend | JDK 21, PostgreSQL 17 (+ pgvector), Redis 8.2.13 |
| Frontend | Node.js 24, npm |
| Embedding | Docker, Docker Compose, Ollama (bge-m3) |

### 설치 및 실행

<details>
<summary><b>⚙️ Backend</b></summary>

```bash
git clone https://github.com/Kosta-Final-1/MAJU_back.git
cd MAJU_back

# 세션 전용 Redis 실행 (자세한 설정은 MAJU_back/README.md 참고)
docker run -d --name maju-redis -p 127.0.0.1:6379:6379 redis:8.2.13

# 환경 변수: src/main/resources/application.properties.example 참고
./gradlew bootRun
```
</details>

<details>
<summary><b>🎨 Frontend</b></summary>

```bash
git clone https://github.com/Kosta-Final-1/MAJU_front.git
cd MAJU_front

npm install
cp .env.example .env   # 값 채우기
npm run dev
```
</details>

<details>
<summary><b>🧠 Embedding Server</b></summary>

```bash
cd MAJU_back/embedding-server
docker compose up -d
```
</details>

> 🔐 환경 변수 실제 값은 저장소에 올리지 않습니다. 필요하면 팀에 문의해 주세요.

### 접속 정보

| 구분 | 주소 |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:8080 |
| 운영 | https://majuhada.xyz |

<br/>

<!-- ===================== FOOTER ===================== -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6b5bd6,50:1b2a5a,100:000d24&height=120&section=footer" width="100%" />

**KOSTA Final Project · Team 1** ✦ 2026

</div>
