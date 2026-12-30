---
arch_diagram: "/assets/img/projects/arch/k-stay-guide.png"
arch_diagram_size: "1000x310"
title: "K-Stay Guide"
order: 0.5
featured: true
monogram: "KS"
accent: "lime"
image: "https://raw.githubusercontent.com/77romin/k-stay-guide/main/docs/screenshots/qa-answer.png"
image_alt: "K-Stay Guide가 외국어 질문에 공식 문서 근거를 인용해 답한 화면"
kind: "AI · RAG · Hackathon"
period: "2026.12"
role: "개인 · AutoRAG 해커톤 본선"
focus: "다국어 질의 변환 · 근거 인용 · 평가셋 기반 개선"
summary: "외국인 근로자와 유학생의 체류 규칙 질문에, 한국어 공식 문서의 근거를 인용해 같은 언어로 답하는 RAG 안내 서비스입니다."
stack: ["Python", "FastAPI", "AutoRAG", "Qwen", "RAG", "BM25", "pytest"]
github: "https://github.com/77romin/k-stay-guide"
video: "https://youtu.be/FD0byvUiD2c"
case_summary:
  title: "외국어 질문을 한국 행정 용어로 바꿔, 검색 정확도를 0.15에서 0.50으로 올렸습니다."
  scope:
    - label: "내 담당"
      text: "개인 참가(Build with Qwen: AutoRAG 해커톤 2026 본선 · Track 2 자유 아이디어). 구현은 AI 코딩 도구에 맡기고, 방향·완료 기준·평가는 직접 정했습니다."
  outcomes:
    - value: "0.15 → 0.50"
      label: "recall@5 · 4개 언어 30문항 평가셋"
      note: "3.3배 · 목표 0.80에는 아직 못 미침"
    - value: "0.85"
      label: "답변 정확도 (qwen3.8-max 채점)"
      note: "마감 직전 0.65로 떨어졌고 원인을 확인하지 못한 채 제출"
    - value: "1.00"
      label: "범위 밖 질문 거절"
      note: "같은 언어로 응답 · 개인정보 노출 0건"
    - value: "11.7초"
      label: "응답 시간 중앙값"
      note: ""
  flows:
    - title: "질문에서 답변까지"
      note: "진한 칸이 recall을 올린 단계"
      rows:
        - label: "질문 그대로"
          tone: "before"
          steps:
            - { t: "외국어 질문", d: "vi · en · zh · ko" }
            - { t: "하이브리드 검색", d: "dense + BM25" }
            - { t: "recall@5 0.15", d: "정답 근거가 상위 5개 안에 드는 비율", tone: "out" }
        - label: "개선 후"
          tone: "after"
          steps:
            - { t: "외국어 질문", d: "vi · en · zh · ko" }
            - { t: "질의 번역", d: "qwen3.8-flash · 언어 감지 → 한국 행정 용어", tone: "key" }
            - { t: "하이브리드 검색", d: "AutoRAG Agent · dense + BM25" }
            - { t: "답변 생성", d: "qwen3.7-plus · 찾은 근거 구절만으로" }
            - { t: "근거와 함께 응답", d: "문서명·쪽·기준일 · 원본 PDF·HWP에 표시", tone: "out" }
    - title: "검색 정확도"
      note: "4개 언어 30문항 평가셋 · 막대 끝 = 1.0"
      bars:
        - { label: "recall@5 · 질문 그대로", value: "0.15", pct: 15, tone: "before" }
        - { label: "recall@5 · 한국어 질의", value: "0.50", pct: 50, tone: "after" }
        - { label: "MRR · 질문 그대로", value: "0.09", pct: 9, tone: "before" }
        - { label: "MRR · 한국어 질의", value: "0.36", pct: 36, tone: "after" }
      caption: "목표 0.80에는 아직 못 미칩니다."
  architecture:
    title: "아키텍처"
    legend_mine: "recall을 올린 단계"
    groups:
      - arrows: true
        nodes:
          - { n: "사용자", d: "vi · en · zh · ko" }
          - { n: "FastAPI", d: "Python 3.12", via: "SSE" }
          - { n: "질의 번역", d: "qwen3.8-flash", via: "LLM", tone: "mine" }
          - { n: "lite 검색", d: "AutoRAG Agent · dense + BM25", via: "ko query" }
          - { n: "답변 생성", d: "qwen3.7-plus", via: "근거" }
  sections:
    - title: "Troubleshooting"
      points:
        - "E-9 근로자와 D-2 유학생은 시간제취업 허가, 사업장 변경, 체류지 신고 같은 규칙을 지켜야 하지만, 규칙은 한국어로 된 수백 쪽 매뉴얼(HWP)과 법령 PDF에만 있습니다."
        - "외국어 질문을 그대로 검색하면 정답 근거가 상위 5개 안에 드는 비율(recall@5)이 0.15였습니다."
    - title: "해결 방법"
      points:
        - "<strong>질의 변환</strong> · Qwen이 질문 언어를 감지하고 한국 행정 용어 질의로 바꿔 AutoRAG 하이브리드 검색(dense + BM25)에 넣었습니다."
        - "<strong>근거만으로 답변</strong> · 답변은 찾은 근거 구절만으로 쓰고, 모든 문장에 문서명·쪽·기준일을 답니다. 근거가 없으면 1345·하이코리아로 안내합니다."
        - "<strong>원문 확인</strong> · 근거를 누르면 원본 PDF·HWP 위에 해당 문장이 표시됩니다."
        - "<strong>평가셋 먼저</strong> · 4개 언어 30문항 평가셋을 먼저 만들고, 같은 셋으로 질문 그대로(E0)와 한국어 질의(E1)를 비교했습니다."
    - title: "나의 고민"
      points:
        - "<strong>아직 목표에 못 미친 검색</strong> · recall@5는 0.50으로 목표 0.80에 미치지 못합니다."
        - "<strong>확인하지 못한 하락</strong> · 마감 직전 정답률이 0.85에서 0.65로 떨어졌고, 원인을 확인하지 못한 채 제출했습니다."
  takeaway:
    text: "기능부터 늘리지 않고 평가셋과 지표를 먼저 정한 뒤, 바꾼 것 하나의 효과를 쟀습니다. 구현은 AI에게 맡기고, 직접 써 보며 방향과 완료 기준을 정했습니다."
    next: "recall@5 목표 0.80"
---
## 프로젝트 개요

K-Stay Guide는 Build with Qwen: AutoRAG 해커톤 2026 본선(Track 2 자유 아이디어)에서 만든 다국어 체류 규칙 안내 서비스입니다. 베트남어·영어·중국어·한국어 질문을 받아 한국어 공식 문서에서 근거를 찾고, 문서명·쪽·기준일과 함께 질문한 언어로 답합니다.
