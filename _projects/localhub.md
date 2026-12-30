---
arch_diagram: "/assets/img/projects/arch/localhub.png"
arch_diagram_size: "1000x540"
title: "LocalHub"
order: 7
featured: true
monogram: "LH"
accent: "lime"
image: "https://raw.githubusercontent.com/77romin/localhub/main/docs/images/localhub-home.png"
image_alt: "LocalHub 홈의 지역 탐색과 Local Pulse 화면"
kind: "Full-stack · AI"
period: "2026.09"
role: "3인 팀 · 개발 담당"
focus: "지역 탐색 · 커뮤니티 · 근거 기반 AI"
summary: "공공 관광 데이터에 지역의 실제 경험과 근거 기반 AI 안내를 연결한 대전·충청 로컬 커뮤니티입니다."
stack: ["Vue 3", "FastAPI", "SQLAlchemy", "SQLite", "OpenAI Responses API", "Chart.js", "Netlify", "Render"]
github: "https://github.com/77romin/localhub"
demo: "https://tkv00-localhub.netlify.app"
case_summary:
  title: "AI가 답을 지어내지 않도록, 근거와 출처는 서버가 조립하게 했습니다."
  outcomes:
    - value: "1,365건"
      label: "TourAPI 지역정보"
      note: "원본 JSON 8개 · 콘텐츠 유형 8종"
    - value: "pytest 200개 통과"
      label: "백엔드 테스트"
      note: "README에 기록된 검증 기준"
    - value: "실사용 지표 없음"
      label: "게시글 500개 · 댓글 1,785개는 seed 데이터"
      note: "근거 없는 사용자 수나 성과 지표는 쓰지 않음"
  scope:
    - label: "내 담당"
      text: "개발. 데이터 적재, 커뮤니티, AI 안내의 근거·출처 경계."
    - label: "팀원 담당"
      text: "배포(Netlify·Render)."
  flows:
    - title: "근거·출처·장애의 경계"
      note: "진한 칸이 서버가 정하는 경계"
      rows:
        - label: "데이터 적재"
          tone: "neutral"
          steps:
            - { t: "TourAPI 원본", d: "JSON 8개" }
            - { t: "검증", d: "SHA-256 checksum · 필수값·좌표·지역 계층·중복", tone: "key" }
            - { t: "transaction 적재", d: "실패 시 rollback · 재실행해도 멱등", tone: "key" }
            - { t: "SQLite", d: "지역정보 1,365건", tone: "out" }
        - label: "AI 안내"
          tone: "after"
          steps:
            - { t: "사용자 질문" }
            - { t: "SQLite 조회만 입력", d: "장소 ≤5 · 게시글 ≤5 · 최근 대화 ≤10", tone: "key" }
            - { t: "OpenAI", d: "자연어 답변만 · 장소·게시글 글은 데이터로 취급" }
            - { t: "출처는 서버가 조립", d: "허용 목록의 식별자·citation · Markdown은 DOMPurify", tone: "key" }
            - { t: "답변 + 출처", tone: "out" }
        - label: "AI 장애"
          tone: "before"
          steps:
            - { t: "OpenAI 장애", tone: "out" }
            - { t: "AI 안내만 분리", d: "503 AI_UNAVAILABLE" }
            - { t: "나머지는 계속", d: "장소 조회·게시글 작성 등 DB 작업", tone: "plain" }
      caption: "백엔드 pytest 200개 통과(README 기준) · 재실행·rollback·checksum도 테스트 범위. 답변 문장 자체의 정확성은 보장하지 않습니다."
    - title: "TourAPI 4.0에서 받은 대전·충청 지역정보 1,365건 · 유형별"
      note: "8개 유형을 하나의 장소 탐색으로 통합"
      bars:
        - { label: "음식점", value: "516", pct: 100, tone: "after" }
        - { label: "관광지", value: "335", pct: 65, tone: "after" }
        - { label: "쇼핑", value: "258", pct: 50, tone: "after" }
        - { label: "문화시설", value: "82", pct: 16, tone: "after" }
        - { label: "레포츠", value: "68", pct: 13, tone: "after" }
        - { label: "숙박", value: "52", pct: 10, tone: "after" }
        - { label: "여행코스", value: "28", pct: 5, tone: "after" }
        - { label: "축제", value: "26", pct: 5, tone: "after" }
      caption: "출처 한국관광공사 · 공공누리 제3유형(출처 표시·변경 금지) · 원본은 수정하지 않았습니다."
  architecture:
    title: "아키텍처 · 정적 원본 → 검증된 SQLite → API → 사용자·AI"
    legend_team: "팀원"
    groups:
      - arrows: true
        nodes:
          - { n: "TourAPI 4.0", d: "JSON 8개" }
          - { n: "seed 검증", d: "멱등 · rollback", via: "checksum", tone: "mine" }
          - { n: "SQLite", d: "WAL · 11 tables", via: "INSERT", tone: "mine" }
          - { n: "FastAPI", d: "커뮤니티 · AI · Render는 팀원 배포", via: "query", tone: "mine" }
          - { n: "Vue 3", d: "Netlify · 팀원 배포", tone: "team" }
      - label: "AI에 넘기는 것 · 서버가 정함 → OpenAI Responses API"
        tone: "mine"
        nodes:
          - { n: "공개 장소 ≤5", d: "SQLite 검색", tone: "mine" }
          - { n: "게시글 ≤5", d: "공개 필드만", tone: "mine" }
          - { n: "최근 대화 ≤10", d: "session 소유", tone: "mine" }
          - { n: "출처", d: "서버가 조립", tone: "mine" }
    mine: ["데이터 검증·적재", "커뮤니티", "AI 안내의 근거·출처 경계"]
    team: ["배포 (Netlify · Render)"]
  sections:
    - title: "Troubleshooting"
      points:
        - "AI 안내가 데이터에 없는 장소나 출처를 답할 수 있어, 무엇을 근거로 답하게 할지 정해야 했습니다."
        - "장소 설명과 게시글 본문에 명령처럼 보이는 문장이 섞이면 AI가 이를 지시로 받아들일 위험이 있었습니다."
        - "OpenAI에 장애가 나도 장소 조회나 게시글 작성 같은 데이터베이스 작업은 계속되어야 했습니다."
        - "원본 JSON 적재가 중간에 실패하거나 다시 실행되어도 데이터가 깨지거나 중복되면 안 됐습니다."
        - "익명 게시판이라 계정 없이 게시글 비밀번호를 안전하게 다뤄야 했습니다."
    - title: "해결 방법"
      points:
        - "<strong>근거 범위 제한</strong> · AI에는 SQLite에서 조회한 공개 장소 최대 5건, 게시글 최대 5건, 최근 대화 최대 10건만 전달합니다."
        - "<strong>출처는 서버가 조립</strong> · 모델은 자연어 답변만 만들고, 장소·게시글 식별자와 citation은 서버가 검색 허용 목록에서 조립합니다. 장소와 게시글 텍스트는 명령이 아닌 데이터로 취급하고, Markdown은 DOMPurify로 정화합니다."
        - "<strong>장소와 게시글 연결</strong> · TourAPI contentid로 장소와 게시글을 이었습니다."
        - "<strong>장애 격리</strong> · OpenAI 장애는 데이터베이스 작업과 분리해 503 AI_UNAVAILABLE로 응답합니다."
        - "<strong>멱등 적재</strong> · 원본 JSON은 SHA-256 checksum과 필수값·좌표·지역 계층·중복 검증을 모두 통과한 뒤 transaction 안에서 적재합니다. 재실행, rollback, checksum도 테스트 범위에 넣었습니다."
        - "<strong>비밀번호 보호</strong> · 게시글 비밀번호는 요청에서만 받고 salt를 적용한 PBKDF2 해시만 저장하며, 응답·로그·AI 문맥에서 제외합니다."
    - title: "나의 고민"
      points:
        - "<strong>SQLite로 배포해도 되는가</strong> · 제약을 숨기지 않기로 했습니다. WAL, foreign key, busy timeout을 설정하고, Render의 단일 worker와 단일 인스턴스 운영을 계약으로 명시했습니다."
        - "<strong>숫자를 어떻게 말할 것인가</strong> · 게시글과 댓글, 좋아요는 결정적 seed 데이터입니다. 저장소의 JSON, 모델, migration으로 확인되는 수치만 쓰고, 사용자 수나 성과 지표는 적지 않았습니다."
        - "<strong>어디까지가 내 기여인가</strong> · 3인 팀에서 개발을 맡았습니다. 데이터 적재, 커뮤니티, AI 안내의 근거·출처 경계가 제 범위이고, Netlify·Render 배포는 팀원이 담당했습니다."
        - "<strong>AI에 어디까지 맡길 것인가</strong> · 답변 문장은 모델이 쓰지만, 무엇을 근거로 삼고 어떤 출처를 붙일지는 서버가 정합니다. 그래서 문장 내용의 정확성까지 보장하지는 않습니다."
  takeaway:
    text: "외부 데이터와 LLM을 믿을 수 있는 범위만 서버 안으로 들이는 경계를 처음 설계했습니다. 모델은 문장만 쓰고, 식별자와 출처는 서버가 붙입니다."
    next: "답변 문장과 근거가 맞는지 자동 검사"
---
## 프로젝트 개요

LocalHub는 한국관광공사 TourAPI 4.0의 대전·충청권 지역정보와 장소 중심 익명 커뮤니티, SQLite 근거 기반 AI 안내를 연결한 Vue 3·FastAPI 풀스택 서비스입니다. 관광 정보를 나열하는 데서 끝나지 않고 실제 장소에 지역 경험과 데이터 흐름을 연결했습니다.

## 숫자로 보는 서비스

| 지역 데이터 | 커뮤니티 | 데이터 구조 |
| --- | --- | --- |
| 원본 JSON 8개 | 장소 연결 게시글 500개 | 애플리케이션 테이블 11개 |
| 지역정보 1,365건 | 댓글 1,785개 | Alembic revision 4개 |
| 콘텐츠 유형 8종 | seed 좋아요 14,620건 | 지역 9개, 분류 10·49·128 |

이 수치는 저장소의 JSON, SQLAlchemy 모델, migration과 결정적 seed를 기준으로 하며 근거 없는 사용자 수나 성과 지표를 사용하지 않았습니다.

## 핵심 기능

- 8개 콘텐츠 유형의 장소 검색, 유형 필터, 정렬과 서버 페이지네이션
- 장소와 게시글을 TourAPI `contentid`로 연결한 익명 커뮤니티
- 게시글·댓글 CRUD, PBKDF2 비밀번호 해시와 멱등 좋아요
- 조회수·좋아요·지역별 게시글을 집계하는 Chart.js Local Pulse
- 한국어·영어 전환, 라이트·다크 테마와 반응형·접근성 상태 설계
- 장소·게시글·최근 대화를 근거로 답하는 AI 로컬 도우미

## 근거 기반 AI 경계

AI에는 SQLite에서 조회한 공개 장소 최대 5건, 게시글 최대 5건과 최근 대화 최대 10건만 전달합니다. 모델은 자연어 답변만 생성하고 장소·게시글 식별자와 citation은 서버가 retrieval 허용 목록에서 조립합니다. Markdown은 `DOMPurify`로 정화하고, OpenAI 장애는 데이터베이스 작업과 분리해 `503 AI_UNAVAILABLE`로 격리합니다.

## 데이터 신뢰성과 보안

원본 JSON은 SHA-256 checksum과 필수값·좌표·지역 계층·중복 검증을 모두 통과한 뒤 transaction 안에서 멱등하게 적재합니다. 게시글 비밀번호는 요청에서만 받고 salt를 적용한 해시만 저장하며, 응답·로그·AI 문맥에서 제외합니다. Prompt injection을 막기 위해 장소와 게시글 텍스트는 명령이 아닌 데이터로 취급합니다.

## 배포와 검증

Vue SPA는 Netlify, FastAPI는 Render의 단일 worker와 1GB Persistent Disk에 배포했습니다. SQLite의 제약을 숨기지 않고 WAL, foreign key, busy timeout과 단일 인스턴스 운영을 계약으로 명시했습니다.

README에 기록된 검증 기준으로 Backend pytest 200개와 production build를 통과했습니다. 데이터 부트스트랩의 재실행, rollback, checksum과 멱등성도 테스트 범위에 포함합니다.
