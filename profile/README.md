<!-- 조직 프로필 README: <org>/.github 저장소의 profile/README.md 로 업로드한다 -->
<!-- 이미지 경로는 profile/ 기준 상대경로(../assets/...)다 -->

<a id="top"></a>

<p align="center">
  <!-- TODO: 배너 이미지 (권장 1280×320, PNG) -->
  <!-- <img src="../assets/banner.png" alt="MorniGent Banner" width="1080" /> -->
</p>

<h1 align="center">🌊 MorniGent | WM 상담 준비·리밸런싱 AI Copilot</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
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
    <strong>Repositories</strong>
    <br>
    <a href="https://github.com/wm-agent-harn/wmah-fe">wmah-fe</a> ·
    <a href="https://github.com/wm-agent-harn/wmah-be">wmah-be</a> ·
    <a href="https://github.com/wm-agent-harn/wmah-agent">wmah-agent</a>
    <br><br>
    <!-- TODO: 데모 URL, API 문서(Swagger/ReDoc) URL -->
    <strong>Demo</strong> TODO
    <br>
    <strong>API Docs</strong> TODO
  </p>

  <h3 align="center">📒 목차</h3>
  <p align="center">
    <a href="#intro">프로젝트 소개</a> |
    <a href="#features">핵심 기능</a> |
    <a href="#principles">설계 원칙</a> |
    <a href="#architecture">아키텍처</a> |
    <a href="#api">주요 API</a> |
    <a href="#tech-stack">기술 스택</a> |
    <a href="#repository">저장소·협업</a> |
    <a href="#team">팀원</a> |
    <a href="#schedule">일정</a>
  </p>
</nav>

<hr />

<h2 id="intro">📖 프로젝트 소개</h2>

### 배경

증권사 WM은 고객 상담 전에 보유자산, 시장 상황, 고객 성향과 투자정책(IPS)을 함께 검토해야 합니다. 이 과정은 여러 시스템을 오가는 수작업이라 시간이 오래 걸리고, 담당자의 연차와 경험에 따라 분석 품질과 설명 방식이 달라집니다.

**MorniGent**(Morning + Intelligence + Agent)는 WM의 아침 상담 준비(Morning Prep)를 에이전트가 돕는다는 뜻입니다. 고객별 시장 브리핑, 포트폴리오 진단, 리밸런싱 제안, 고객 제안서와 사후관리 초안을 만듭니다.

### 목표

- 흩어진 고객·상품·시장 정보를 하나의 상담 맥락으로 통합
- 평가금액, 비중, 괴리율 계산에서 생기는 수작업 오류 제거
- 조직의 House View를 모든 고객 상담에 일관되게 반영
- 고객 성향과 IPS에 맞는 리밸런싱 초안을 빠르게 생성
- 금지 표현과 필수 고지를 자동 검사해 컴플라이언스 위험 완화

### 목표 및 측정 예시

> 목표치 또는 특정 테스트 환경의 측정 예시이며 운영 SLA가 아닙니다.

| 업무 | 목표·측정 예시 |
|---|---|
| 고객 선택 후 분석 결과 생성 | 약 5~40초 |
| 자산 50억 규모 포트폴리오 구조 진단 | 약 36초 (기존 수작업 약 20~30분) |
| 리밸런싱 조치안·고객 설명문 생성 | 약 40초 |
| WM 상담 준비 전체 | 기존 약 1시간 → 목표 약 10분 |

### 서비스 화면

<!-- TODO: 화면 캡처를 assets/ 에 넣고 주석 해제 (권장 너비 720px) -->
<!--
<p align="center"><img src="../assets/briefing.png" alt="데일리 시장 브리핑" width="720" /></p>
<p align="center"><em>데일리 시장 브리핑 (House View)</em></p>
<p align="center"><img src="../assets/portfolio.png" alt="포트폴리오 진단" width="720" /></p>
<p align="center"><em>포트폴리오 AI 의견</em></p>
<p align="center"><img src="../assets/rebalancing.png" alt="리밸런싱" width="720" /></p>
<p align="center"><em>리밸런싱 제안</em></p>
<p align="center"><img src="../assets/proposal.png" alt="제안서" width="720" /></p>
<p align="center"><em>고객 제안서</em></p>
<p align="center"><img src="../assets/chat.png" alt="채팅" width="720" /></p>
<p align="center"><em>상담 채팅</em></p>
-->

<hr />

<h2 id="features">⚙️ 핵심 기능</h2>

| Agent | 역할 | 주요 출력 | 활용 화면 |
|---|---|---|---|
| 🏛️ **House View** | 시장 지수·환율·금리로 시장 국면을 판정 | 시장 모드, 축별 상태와 근거, 승인 상태 | 데일리 시장 브리핑 |
| 📊 **Portfolio** | IPS 목표 비중과 현재 비중의 괴리를 진단 | 상태, 요약, 핵심 발견, 주의사항 | 포트폴리오 AI 의견 |
| ⚖️ **Rebalancing** | SAA → TAA → Target을 정하고 매매안을 생성 | 배분 비교, 매매 액션, 영향 분석, 경고 | 리밸런싱 |
| 📝 **Proposal** | 리밸런싱 결과로 고객용 제안서 작성 | 표지, 본문 섹션, 고지 문구 | 제안서 |
| 🔔 **Aftercare** | 점검이 필요한 고객을 고르고 연락 초안 작성 | 고객 카드(감지 사유, 다음 조치, 초안) | 사후관리 |
| 💬 **Chat** | 질문 의도를 분류하고 도구 결과로 답변 | 답변, 출처, 적합성 판정 | 상담 채팅 |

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

<h2 id="principles">🧠 설계 원칙</h2>

### 1) 숫자는 계산하고, 설명은 생성한다

- 평가금액, 비중, 괴리율, 밴드와 조치 판정은 **결정론적 엔진**이 계산합니다. 같은 입력이면 같은 결과가 나옵니다.
- LLM은 확정된 숫자를 바꾸지 않고, 고객 맥락에 맞는 설명만 씁니다.
- 계산 근거, 데이터 기준시점과 경고를 함께 남겨 사후에 검증할 수 있습니다.

### 2) 판단 기준은 하나로 둔다 (SSoT)

- **시장 판단:** House View의 시장 평가와 자산배분 방향
- **고객 목표:** 합의된 IPS의 SAA 목표 비중과 허용 밴드
- **Fail-safe:** House View가 없거나 실패하면 추측하지 않고 SAA로 돌아갑니다.

### 3) 컴플라이언스 2단 게이트

1. **규칙 엔진:** 금지어와 필수 고지를 검사하고, 명백한 위반은 차단합니다.
2. **LLM-as-Judge:** 근거 누락, 표현 수위, 고객 적합성을 표시해 WM 검토를 돕습니다. 단독으로 차단하지 않습니다.

### 4) 최종 결정은 WM이 한다 (HITL)

- 모든 산출물은 WM 검토용 초안입니다. AI가 투자 판단이나 거래를 확정하지 않습니다.
- 데이터나 근거가 부족하면 빈칸을 채우지 않고 `근거 부족` 또는 `추천 불가`를 반환합니다.

<hr />

<h2 id="architecture">🚧 시스템 아키텍처</h2>

```mermaid
flowchart LR
    WM[WM 직원] --> FE["wmah-fe<br/>Next.js"]
    FE --> BE["wmah-be<br/>FastAPI · Worker"]
    BE -->|"POST /v1/runs"| Agent["wmah-agent<br/>LangGraph Multi-Agent"]
    BE --> DB[(PostgreSQL<br/>Data Mart · Source)]
    BE --> Redis[(Redis<br/>비동기 작업 큐)]
    Agent --> LLM[LLM 게이트웨이]
    Agent --> Obs[LangSmith<br/>추적·계측]
```

| 저장소 | 역할 |
|---|---|
| [`wmah-fe`](https://github.com/wm-agent-harn/wmah-fe) | WM 업무 화면: 로그인, 고객 선택, Agent 결과 검토·승인 |
| [`wmah-be`](https://github.com/wm-agent-harn/wmah-be) | 인증, 업무 API, DB 조회와 Agent 입력 조립, 결과 저장, 비동기 작업 |
| [`wmah-agent`](https://github.com/wm-agent-harn/wmah-agent) | Agent 실행 서버, 결정론적 엔진, 프롬프트·도구, 평가 |

<!-- TODO: 배포·인프라 아키텍처 이미지 (assets/infra.png) -->

<hr />

<h2 id="api">🔑 주요 API (요약)</h2>

### Agent 실행 계약 (BE → Agent)

| Method | Endpoint | 설명 |
|---|---|---|
| `POST` | `/v1/runs` | Agent 실행. `RunRequest` → `RunResult` (서비스 토큰 인증) |
| `GET` | `/health` | 상태 확인 (LLM 호출 없음) |

<details>
  <summary><strong>RunRequest / RunResult 형태 보기</strong></summary>

```jsonc
// RunRequest
{
  "contract_version": "1",
  "agent_id": "rebalancing",          // house_view | portfolio_opinion | rebalancing | proposal | aftercare | chat
  "request_id": "BE가 발급한 요청 ID",
  "trace_id": null,
  "data_as_of": "2026-12-01",
  "context": {
    "actor_id": "직원 ID",
    "customer_id": "고객 ID",
    "allowed_agents": ["rebalancing", "house_view"],
    "purpose": "rebalancing_proposal"
  },
  "payload": { /* Agent별 입력 */ }
}

// RunResult
{
  "contract_version": "1",
  "request_id": "...",
  "run_id": "서버 발급 uuid",
  "agent_id": "rebalancing",
  "status": "succeeded",             // succeeded | failed | timed_out | interrupted
  "result": { /* Agent별 출력 */ },
  "error": null,
  "usage": { /* 토큰 사용량 */ },
  "timings": { /* 단계별 소요 시간 */ },
  "data_as_of": "2026-12-01"
}
```

</details>

### 업무 API (FE → BE)

<!-- TODO: wmah-be의 주요 엔드포인트로 채우기 -->

| 영역 | Method | Endpoint | 설명 |
|---|---|---|---|
| 인증 | TODO | TODO | TODO |
| 고객 | TODO | TODO | TODO |
| House View | TODO | TODO | TODO |
| 포트폴리오·리밸런싱 | TODO | TODO | TODO |
| 제안서 | TODO | TODO | TODO |
| 사후관리 | TODO | TODO | TODO |
| 채팅 | TODO | TODO | TODO |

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
  <img src="https://img.shields.io/badge/Starlette-000000?style=for-the-badge" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" />
</p>

<h3 align="center">Data / Infra</h3>
<p align="center">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white" />
  <!-- TODO: 배포·CI 도구 (예: Docker, GitHub Actions, 클라우드) -->
</p>

<hr />

<h2 id="repository">📦 저장소 · 협업 규칙</h2>

### 브랜치 전략

| 브랜치 | 용도 |
|---|---|
| `main` | 배포 기준 |
| `dev` | 통합 개발 (PR 대상) |
| `feat/*` | 기능 개발 |
| `fix/*` | 버그 수정 |
| `docs/*`, `design/*` | 문서·설계 |

<!-- TODO: 실제 운영 중인 브랜치 규칙과 다르면 수정 -->

### PR 규칙

- `dev`를 대상으로 PR을 올리고, 리뷰 승인 후 머지합니다.
- Agent 변경은 FE → BE → Agent 실제 경로에서 동작을 확인한 뒤 머지합니다.
<!-- TODO: 리뷰어 수, 머지 방식(squash/merge) 확정 -->

### 커밋 컨벤션 (Conventional Commits)

```
<type>(<scope>): <summary>

feat(rebalancing): add excluded_code for customer-safe proposal text
fix(house_view): enforce safety gates and guard LLM text
docs(persona-ips): add P05 example
```

| type | 의미 |
|---|---|
| `feat` | 기능 추가 |
| `fix` | 버그 수정 |
| `docs` | 문서 |
| `test` | 테스트 |
| `chore` | 빌드·도구·기타 |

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
| TODO | 구현 | Agent·BE·FE 개발, 통합 |
| TODO | 검증 | 평가, 성능 측정, 안정화 |

### 작업 관리

- GitHub Issues / Pull Requests로 작업과 리뷰를 관리합니다.
- 설계·DB 명세는 각 저장소의 `docs/`에 Markdown으로 관리합니다.
<!-- TODO: Notion 등 외부 문서 링크 -->

<hr />

<p align="center">
  <sub>MorniGent의 모든 산출물은 WM 검토용 초안이며, 투자 권유나 거래를 자동으로 확정하지 않습니다.</sub>
  <br>
  <a href="#top">⬆ 맨 위로</a>
</p>
