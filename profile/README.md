<!-- 조직 프로필 README: wm-agent-harn/.github 저장소의 profile/README.md 로 업로드한다 -->
<!-- 이미지 경로는 profile/ 기준 상대경로(../assets/...)다 -->

<a id="top"></a>

<p align="center">
  <!-- TODO: 배너 이미지 (권장 1280×320, PNG) 추가 후 주석 해제 -->
  <!-- <img src="../assets/banner.png" alt="MorniGent Banner" width="1080" /> -->
</p>

<h1 align="center">🌊 MorniGent | WM 상담 준비·리밸런싱 AI Copilot</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <!-- TODO: 라이선스 확정 후 배지 추가 -->
</p>

<p align="center"><em>WM 상담 준비 시간을 약 1시간에서 10분 수준으로 줄이는 것을 목표로 하는 AI 업무 비서</em></p>
<p align="center"><em>고객 IPS와 House View를 기준으로 포트폴리오 진단·리밸런싱·제안서 초안을 생성</em></p>
<p align="center"><em>수치는 결정론적으로 계산하고, 최종 판단은 언제나 WM이 내리는 Human-in-the-Loop 구조</em></p>

<hr />

<nav id="links">
  <p align="center">
    <!-- TODO: 데모 URL, API 문서 URL, 발표 영상 URL -->
    <strong>Demo</strong> TODO &nbsp;|&nbsp; <strong>API Docs</strong> TODO &nbsp;|&nbsp; <strong>발표 영상</strong> TODO
  </p>

  <h3 align="center">📒 목차</h3>
  <p align="center">
    <a href="#summary">한 장 요약</a> |
    <a href="#screens">주요 화면</a> |
    <a href="#results">성과</a> |
    <a href="#architecture">전체 아키텍처</a> |
    <a href="#parts">파트별 소개</a> |
    <a href="#repositories">저장소</a> |
    <a href="#tech-stack">기술 스택</a> |
    <a href="#team">팀원</a> |
    <a href="#schedule">일정</a>
  </p>
</nav>

<hr />

<h2 id="summary">📌 한 장 요약</h2>

| 구분 | 내용 |
|---|---|
| **문제** | WM은 상담 전에 보유자산, 시장 상황, 고객 성향과 IPS를 여러 시스템에서 직접 모아 검토합니다. 오래 걸리고, 담당자에 따라 분석 품질이 달라집니다. |
| **해결** | 고객·포트폴리오·시장 데이터와 조직의 House View를 결합해, Agent가 진단·리밸런싱·제안서·사후관리 초안을 만듭니다. |
| **핵심 원칙** | 숫자는 결정론적 엔진이 계산하고 LLM은 설명만 합니다. 모든 결과는 WM이 검토·승인합니다. |
| **사용자** | 증권사 WM (자산관리 담당자) |
| **목표** | 상담 준비 약 1시간 → 약 10분 |

**MorniGent**(Morning + Intelligence + Agent)는 WM의 아침 상담 준비(Morning Prep)를 에이전트가 돕는다는 뜻입니다.

### Agent 구성

| Agent | 역할 | 활용 화면 |
|---|---|---|
| 🏛️ **House View** | 시장 지수·환율·금리로 시장 국면을 판정 | 데일리 시장 브리핑 |
| 📊 **Portfolio** | IPS 목표 비중과 현재 비중의 괴리를 진단 | 포트폴리오 AI 의견 |
| ⚖️ **Rebalancing** | SAA → TAA → Target을 정하고 매매안을 생성 | 리밸런싱 |
| 📝 **Proposal** | 리밸런싱 결과로 고객용 제안서 작성 | 제안서 |
| 🔔 **Aftercare** | 점검이 필요한 고객을 고르고 연락 초안 작성 | 사후관리 |
| 💬 **Chat** | 질문 의도를 분류하고 도구 결과로 답변 | 상담 채팅 |

### 서비스 흐름

```mermaid
flowchart LR
    Login[WM 로그인] --> Customer[고객 선택]
    Customer --> HV[House View<br/>시장 국면]
    Customer --> PF[Portfolio<br/>괴리 진단]
    HV --> RB[Rebalancing<br/>SAA→TAA→Target·매매안]
    PF --> RB
    RB --> PR[Proposal<br/>고객 제안서]
    HV --> AC[Aftercare<br/>점검 고객·연락 초안]
    Customer --> CH[Chat<br/>자유 질문]
    PR --> Review{{WM 검토·승인}}
    AC --> Review
    CH --> Review
    Review --> Consult([고객 상담])
```

<hr />

<h2 id="screens">🖥️ 주요 화면</h2>

<!-- 1열 1행 1화면. 이미지를 assets/ 에 넣은 뒤 해당 줄의 주석과 "TODO: ..." 를 지운다 -->
<!-- Agent 동작은 GIF(너비 1280px 녹화, 10MB 이하), 정적 화면은 PNG -->

### 1. 로그인 · 오늘 할 일

- 직원 로그인 후 오늘 상담할 고객과 처리할 일을 한눈에 확인

| <!-- <img src="../assets/login.png" alt="로그인" width="860" /> --> TODO: `login.png` |
|:---:|
| 로그인 |

| <!-- <img src="../assets/dashboard.png" alt="오늘 할 일 (대시보드)" width="860" /> --> TODO: `dashboard.png` |
|:---:|
| 오늘 할 일 (대시보드) |

### 2. 고객 관리

- 고객 검색과 목록, 고객별 통합 개요(성향·IPS·보유자산·상담 이력)

| <!-- <img src="../assets/customers.gif" alt="고객 검색 → 고객 통합 개요" width="860" /> --> TODO: `customers.gif` |
|:---:|
| 고객 검색 → 고객 통합 개요 |

### 3. 🏛️ House View Agent — 데일리 시장 브리핑

- 시장 지수·환율·금리로 판정한 시장 국면과 축별 근거
- 판본 기준일 선택, 승인·반려

| <!-- <img src="../assets/agent-house-view.gif" alt="데일리 시장 브리핑 조회와 승인" width="860" /> --> TODO: `agent-house-view.gif` |
|:---:|
| 데일리 시장 브리핑 조회와 승인 |

### 4. 📊 Portfolio Agent — 포트폴리오 분석

- IPS 목표 비중과 현재 비중 비교, 괴리 진단
- AI 의견(요약·핵심 발견·주의사항)과 재무목표

| <!-- <img src="../assets/agent-portfolio.gif" alt="포트폴리오 분석과 AI 의견" width="860" /> --> TODO: `agent-portfolio.gif` |
|:---:|
| 포트폴리오 분석과 AI 의견 |

### 5. ⚖️ Rebalancing Agent — 리밸런싱 제안

- 실행 후 진행 상태 확인, SAA → TAA → Target 배분 비교
- 매매안, 영향 분석, 경고와 계산 출처(ENGINE/LLM)

| <!-- <img src="../assets/agent-rebalancing.gif" alt="리밸런싱 실행 → 배분 비교 → 매매안" width="860" /> --> TODO: `agent-rebalancing.gif` |
|:---:|
| 리밸런싱 실행 → 배분 비교 → 매매안 |

### 6. 📝 Proposal Agent — 고객 제안서

- 리밸런싱 결과로 제안서 생성, 미리보기와 편집
- 고지 문구 포함, 파일로 내보내기

| <!-- <img src="../assets/agent-proposal.gif" alt="제안서 생성 → 편집 → 내보내기" width="860" /> --> TODO: `agent-proposal.gif` |
|:---:|
| 제안서 생성 → 편집 → 내보내기 |

| <!-- <img src="../assets/proposal-export.png" alt="내보낸 제안서 결과물" width="860" /> --> TODO: `proposal-export.png` |
|:---:|
| 내보낸 제안서 결과물 |

### 7. 🔔 Aftercare Agent — 사후관리

- 알림 조건 설정 후 실행, 점검이 필요한 고객 카드와 감지 근거
- 다음 조치와 연락 초안

| <!-- <img src="../assets/agent-aftercare.gif" alt="알림 설정 → 실행 → 알림 후보와 연락 초안" width="860" /> --> TODO: `agent-aftercare.gif` |
|:---:|
| 알림 설정 → 실행 → 알림 후보와 연락 초안 |

### 8. 💬 Chat Agent — AI 상담 허브

- 보고 있는 화면과 고객 맥락을 반영한 질의응답
- 답변 출처와 적합성 판정

| <!-- <img src="../assets/agent-chat.gif" alt="화면 맥락 기반 질문과 답변" width="860" /> --> TODO: `agent-chat.gif` |
|:---:|
| 화면 맥락 기반 질문과 답변 |

### 9. 고객 대면 모드

- 상담 중 고객에게 보여줄 수 있는 화면 공유 보기, 글자 크게

| <!-- <img src="../assets/share-mode.png" alt="화면 공유 보기" width="860" /> --> TODO: `share-mode.png` |
|:---:|
| 화면 공유 보기 |

<hr />

<h2 id="results">🏆 성과</h2>

### 업무 시간 단축

> 목표치 또는 특정 테스트 환경의 측정 예시이며 운영 SLA가 아닙니다.

| 업무 | 기존 | MorniGent |
|---|---|---|
| 고객 선택 후 분석 결과 생성 | — | 약 5~40초 |
| 자산 50억 규모 포트폴리오 구조 진단 | 수작업 약 20~30분 | 약 36초 |
| 리밸런싱 조치안·고객 설명문 생성 | TODO | 약 40초 |
| WM 상담 준비 전체 | 약 1시간 | 목표 약 10분 |

### 품질·안정성

<!-- TODO: wmah-agent 평가 결과(pass@k, 골든 비교, 부하 테스트)와 측정일·조건으로 채우기 -->

| 지표 | 결과 | 측정 조건 |
|---|---|---|
| Agent 평가 통과율 (pass@k) | TODO | TODO |
| 결정론적 계산 재현성 (같은 입력 → 같은 숫자) | TODO | TODO |
| 컴플라이언스 게이트 검출률 | TODO | TODO |
| 동시 실행 부하 테스트 | TODO | TODO |
| 가상 고객 데이터 정합성 검증 | TODO | TODO |

### 수상·발표

<!-- TODO: 수상 내역, 발표 일정, 외부 피드백 -->
- TODO

<hr />

<h2 id="architecture">🚧 전체 아키텍처</h2>

```mermaid
flowchart LR
    WM[WM 직원] --> FE["🖥️ wmah-fe<br/>Next.js"]
    FE --> BE["⚙️ wmah-be<br/>FastAPI · Worker"]
    BE -->|"POST /v1/runs"| Agent["🧠 wmah-agent<br/>LangGraph Multi-Agent"]
    BE --> DB[("PostgreSQL<br/>Data Mart · Source")]
    Agent --> LAG["🔐 wmah-llm-auth-gateway<br/>LLM 인증·사용량"]
    LAG --> LLM[LLM Provider]

    subgraph DE["🗄️ Data Engineering"]
        Ext["외부 데이터<br/>KIS 시세 · ECOS 거시지표"] --> ETL["wmah-data<br/>수집·정제·적재"]
        Vault["wmah-key-vault<br/>secret 주입"] -.-> ETL
        Vault -.-> LAG
        Infra["wmah-infra<br/>개발 환경 구성"]
    end

    ETL --> DB
    Persona["👤 wmah-persona<br/>가상 고객·IPS·포트폴리오"] --> DB
```

| 레이어 | 저장소 | 한 줄 요약 |
|---|---|---|
| 화면 | `wmah-fe` | WM 업무 화면과 Agent 결과 시각화 |
| 서버 | `wmah-be` | 업무 API, DB 조회와 Agent 입력 조립, 결과 저장 |
| AI | `wmah-agent` | 6개 Agent 실행 서버와 결정론적 금융 계산 |
| 데이터 | `wmah-data` | 시장·상품 데이터 수집·정제·적재, 스키마 관리 |
| 운영 | `wmah-infra` · `wmah-key-vault` · `wmah-llm-auth-gateway` | 개발 환경, secret 관리, LLM 접근 통제 |
| 테스트 데이터 | `wmah-persona` | 가상 고객·투자성향·IPS·보유 포트폴리오 생성과 검증 |

<hr />

<h2 id="parts">🧩 파트별 소개</h2>

<!-- 각 파트: 무엇을 하는지 → 아키텍처 요약 → 대표 산출물 → 자세히 보기 -->

### 🖥️ Frontend — [`wmah-fe`](https://github.com/wm-agent-harn/wmah-fe)

WM이 고객을 고르고, Agent 결과를 검토·승인하는 업무 화면입니다.

- **주요 화면:** 로그인, 고객 선택, 시장 브리핑, 포트폴리오, 리밸런싱, 제안서, 사후관리, 채팅
- **요청 흐름:** 화면 동작 → BE API 호출 → Agent 응답을 카드·표·차트로 표시
- **HITL:** 모든 Agent 결과에 검토·수정·승인 단계를 둠

<!-- TODO: 화면–API 연결 구조 이미지 (assets/fe-api-map.png) -->

### ⚙️ Backend — [`wmah-be`](https://github.com/wm-agent-harn/wmah-be)

FE 요청을 받아 DB에서 데이터를 모으고, Agent를 호출하고, 결과를 저장합니다.

- **API:** 인증, 고객, House View, 포트폴리오·리밸런싱, 제안서, 사후관리, 채팅
- **Agent 연동:** Agent 실행 계약 v1(`POST /v1/runs`)로 호출, 오래 걸리는 작업은 Worker로 비동기 처리
- **예외 처리:** Agent 실패·시간 초과를 화면에 맞는 응답으로 변환

<!-- TODO: 요청 처리 시퀀스 다이어그램 (assets/be-sequence.png) -->

### 🧠 Agent — [`wmah-agent`](https://github.com/wm-agent-harn/wmah-agent)

6개 Agent와 이를 실행하는 하네스입니다.

- **구조:** LangGraph Workflow, 공통 실행 하네스(마감 시간, 권한, LLM 사용량 계측)
- **의사결정:** 비중·괴리율·밴드·매매 수량은 결정론적 엔진이 계산하고, LLM은 근거 설명만 생성
- **검증:** 컴플라이언스 2단 게이트(규칙 엔진 → LLM-as-Judge), pass@k 평가, 골든 비교 테스트
- **Fail-safe:** House View가 없거나 실패하면 추측하지 않고 SAA로 복귀

<!-- TODO: Agent 구조도, LangSmith 실행 Trace 캡처, 평가 결과 표 -->

### 🗄️ Data Engineering — [`wmah-data`](https://github.com/wm-agent-harn/wmah-data) · [`wmah-infra`](https://github.com/wm-agent-harn/wmah-infra) · [`wmah-key-vault`](https://github.com/wm-agent-harn/wmah-key-vault) · [`wmah-llm-auth-gateway`](https://github.com/wm-agent-harn/wmah-llm-auth-gateway)

금융 데이터를 모아 DB/Mart를 만들고, Agent가 안전하게 데이터와 LLM에 접근하도록 운영 기반을 제공합니다.

| 저장소 | 역할 |
|---|---|
| `wmah-data` | KIS 일별 시세, ECOS 거시지표, 종목 마스터 수집 → Bronze/Silver 적재, Flyway 마이그레이션, 스키마 계약 테스트, Grafana 대시보드 |
| `wmah-infra` | 로컬·공유 개발 환경 구성 |
| `wmah-key-vault` | 배치·서비스 실행 시 secret을 환경변수로 주입 (코드에 secret을 두지 않음) |
| `wmah-llm-auth-gateway` | OpenAI 호환 LLM 프록시. 팀·개인별 키 발급·폐기와 사용량 조회 |

<!-- TODO: 데이터 파이프라인 구조도, ERD, 배치 실행 로그, 데이터 조회 결과 -->

### 👤 Persona Data — [`wmah-persona`](https://github.com/wm-agent-harn/wmah-persona)

실제 고객 데이터 없이 개발·검증할 수 있도록 가상 고객 데이터를 만듭니다.

- **생성 대상:** 고객 페르소나, 투자성향과 위험등급, IPS, SAA 목표 비중, 보유 포트폴리오
- **생성 규칙:** 투자성향별 위험등급 정의 → IPS 생성 규칙 → SAA 매핑 → 포트폴리오 생성
- **정합성 검증:** 비중 합계, 밴드, 금지상품, 식별자 매핑을 자동 검사하고 Agent 입력 형태와 대조

<!-- TODO: 페르소나 생성 Workflow, IPS·SAA 매핑 규칙표, 가상 고객 데이터 예시, 검증 결과 -->

<hr />

<h2 id="repositories">📦 저장소</h2>

| 파트 | 저장소 | 설명 |
|---|---|---|
| ⭐ 메인 | [`.github`](https://github.com/wm-agent-harn/.github) | 조직 프로필 README와 공통 GitHub 설정 |
| 🖥️ Frontend | [`wmah-fe`](https://github.com/wm-agent-harn/wmah-fe) | WM 업무 화면과 Agent 결과 시각화 |
| ⚙️ Backend | [`wmah-be`](https://github.com/wm-agent-harn/wmah-be) | 업무 API, Agent 호출, 데이터 연동 |
| 🧠 Agent | [`wmah-agent`](https://github.com/wm-agent-harn/wmah-agent) | Multi-Agent Workflow와 금융 계산·검증 로직 |
| 🗄️ Data | [`wmah-data`](https://github.com/wm-agent-harn/wmah-data) | 금융 데이터 수집·정제·적재와 DB 스키마 |
| 🗄️ Data | [`wmah-infra`](https://github.com/wm-agent-harn/wmah-infra) | 개발 환경 인프라 구성 |
| 🗄️ Data | [`wmah-key-vault`](https://github.com/wm-agent-harn/wmah-key-vault) | 서비스 공용 secret 관리 |
| 🗄️ Data | [`wmah-llm-auth-gateway`](https://github.com/wm-agent-harn/wmah-llm-auth-gateway) | LLM 접근 인증·키 관리·사용량 조회 |
| 👤 Persona | [`wmah-persona`](https://github.com/wm-agent-harn/wmah-persona) | 가상 고객·IPS·포트폴리오 데이터 생성과 검증 |

### 협업 규칙

- **브랜치:** `main`(배포) ← `dev`(통합) ← `feat/*`, `fix/*`, `docs/*`, `design/*`
- **PR:** `dev`를 대상으로 올리고 리뷰 승인 후 머지 <!-- TODO: 리뷰어 수, 머지 방식 -->
- **커밋:** Conventional Commits — `feat(rebalancing): ...`, `fix(house_view): ...`, `docs(persona-ips): ...`

<hr />

<h2 id="tech-stack">🧰 기술 스택</h2>

<h3 align="center">Frontend</h3>
<p align="center">
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" />
</p>

<h3 align="center">Backend</h3>
<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" />
  <img src="https://img.shields.io/badge/Alembic-6BA81E?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
</p>

<h3 align="center">AI Agent</h3>
<p align="center">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenAI_SDK-412991?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" />
</p>

<h3 align="center">Data / Infra</h3>
<p align="center">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white" />
  <!-- TODO: 배포·CI 도구 (예: GitHub Actions, 클라우드) -->
</p>

<hr />

<h2 id="team">👥 팀원 구성</h2>

| 김이정 | 김영운 | 황종훈 | 김민섭 |
|:---:|:---:|:---:|:---:|
| <a href="https://github.com/shashamalone"><img src="https://github.com/shashamalone.png" width="100" /></a> | <a href="https://github.com/ktheodoreyw"><img src="https://github.com/ktheodoreyw.png" width="100" /></a> | <a href="https://github.com/hoonly01"><img src="https://github.com/hoonly01.png" width="100" /></a> | <a href="https://github.com/GarlicCook"><img src="https://github.com/GarlicCook.png" width="100" /></a> |
| [@shashamalone](https://github.com/shashamalone) | [@ktheodoreyw](https://github.com/ktheodoreyw) | [@hoonly01](https://github.com/hoonly01) | [@GarlicCook](https://github.com/GarlicCook) |
| **PO · Frontend · AI Agent** | **PM · Persona Data** | **Data Engineering · Infra** | **Backend · DB** |
| 서비스 기획, 화면 설계<br/>도메인 지식 학습<br/>Agent 개발 및 평가 | 프로젝트 관리<br/>고객 페르소나 데이터 생성 | 데이터 엔지니어링<br/>인프라 구축<br/>LLM Gateway 구축 | DB 구축, API 구축<br/>Redis 등 운영 관리<br/>서버 배포 |
| [`wmah-fe`](https://github.com/wm-agent-harn/wmah-fe) · [`wmah-agent`](https://github.com/wm-agent-harn/wmah-agent) | [`wmah-persona`](https://github.com/wm-agent-harn/wmah-persona) | [`wmah-data`](https://github.com/wm-agent-harn/wmah-data) · [`wmah-infra`](https://github.com/wm-agent-harn/wmah-infra) | [`wmah-be`](https://github.com/wm-agent-harn/wmah-be) |

<hr />

<h2 id="schedule">🗓️ 개발 기간 · 작업 관리</h2>

<!-- TODO: 실제 일정으로 채우기 -->

| 기간 | 단계 | 주요 작업 |
|---|---|---|
| TODO | 기획 | 요구사항 정의, 데이터 조사 |
| TODO | 설계 | DB·Agent 입출력 계약, 화면 설계 |
| TODO | 구현 | Agent·BE·FE·Data 개발과 통합 |
| TODO | 검증 | 평가, 성능 측정, 안정화 |

- GitHub Issues / Pull Requests로 작업과 리뷰를 관리합니다.
- 설계·DB 명세는 각 저장소의 `docs/`에 Markdown으로 관리합니다. <!-- TODO: Notion 등 외부 문서 링크 -->

<hr />

<p align="center">
  <sub>MorniGent의 모든 산출물은 WM 검토용 초안이며, 투자 권유나 거래를 자동으로 확정하지 않습니다.</sub>
  <br>
  <a href="#top">⬆ 맨 위로</a>
</p>
