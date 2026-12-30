---
arch_diagram: "/assets/img/projects/arch/mapmates.png"
arch_diagram_size: "1140x540"
title: "너랑 갈.지도 · withYouMap"
order: 0
home_order: 1
featured: true
monogram: "WM"
accent: "amber"
image: "https://raw.githubusercontent.com/77romin/mapmates/main/allfiles/docs/screens/v3/01_home.jpg"
image_alt: "너랑 갈.지도 홈: 모집 중인 동행 카드와 분류"
kind: "Full-stack · Team Project"
period: "2026.11–12"
role: "2인 팀 · 매칭 엔진·신뢰·배포 담당"
focus: "양방향 동행 매칭 · 평가·여권 · 서비스 운영"
summary: "여행 일정으로 만나는 AI 동행 매칭 서비스입니다. 서로의 여행 조건을 양방향으로 비교하고, 다녀온 뒤의 평가를 여행 여권에 쌓습니다."
stack: ["Java", "Spring Boot 4", "MyBatis", "MySQL", "Vue 3", "Vite", "Spring AI", "Leaflet", "Docker", "GitHub Actions"]
github: "https://github.com/77romin/mapmates"
demo: "https://withyoumap.letsgomin.com"
video: "https://youtu.be/JxXsxX0VywY"
static_readme: true
case_summary:
  title: "한쪽만 마음에 드는 추천에서, 서로 맞는 동행을 찾는 양방향 매칭으로."
  scope:
    - label: "내 담당 · 최신 README 역할표 기준"
      text: "매칭 엔진과 동행 찾기 화면, 캐리어 챗봇, 회원·인증, 받은 요청 수락·거절과 동행 완료, 평가·여행 여권·여행 지도, 신고·차단·관리자 화면, 서버 배포."
    - label: "팀원 담당"
      text: "일정과 지도, 모집글과 동행 요청 보내기, 말로 찾기와 추천 이유 문장(LLM), 홈·동행 모집 화면, 화면 디자인 정리."
  outcomes:
    - value: "31.6 → 72.4%"
      label: "1순위 추천이 양쪽 모두 0.7 이상 맞는 비율 (E2 → E3)"
      note: "오프라인 시뮬레이션 · 실사용자 수락률은 아직 재지 않음"
    - value: "62개"
      label: "내가 쓴 매칭 단위 테스트"
      note: "설계 문서의 예시 점수를 그대로 재현"
    - value: "12 / 12회 통과"
      label: "다른 실행과 겹쳐 돌린 MatchApiTest"
      note: "고치기 전에는 4번 모두 실패"
    - value: "37회"
      label: "자동 배포 성공"
      note: "GitHub Actions 기록"
  flows:
    - title: "추천 순위가 정해지는 방식"
      note: "점수와 순위는 서버만 정함"
      rows:
        - label: "E2 · 한 방향"
          tone: "before"
          steps:
            - { t: "내 조건", d: "예산·속도·관심사·시간" }
            - { t: "내 쪽 점수만", d: "상대 조건은 보지 않음" }
            - { t: "내 만족 순", d: "1위가 나를 거절할 수 있음", tone: "out" }
        - label: "E3 · 양방향"
          tone: "after"
          steps:
            - { t: "필수 조건 15가지", d: "확인 못 하면 통과 아님", tone: "key" }
            - { t: "A→B · B→A", d: "정보 없는 항목은 뺌" }
            - { t: "조화평균", d: "한쪽만 높으면 낮아짐", tone: "key" }
            - { t: "순위 + 근거", d: "맞은 항목 · 미리 이야기할 점", tone: "out" }
    - title: "1순위 후보의 평균 선호도"
      note: "0~1 · 막대 끝 = 1.0"
      bars:
        - { label: "상대 → 나 · E2", value: "0.64", pct: 64, tone: "before" }
        - { label: "상대 → 나 · E3", value: "0.79", pct: 79, tone: "after" }
        - { label: "나 → 상대 · E2", value: "0.86", pct: 86, tone: "before" }
        - { label: "나 → 상대 · E3", value: "0.80", pct: 80, tone: "after" }
      caption: "내 선호를 0.06 양보하고 상대 선호를 0.15 올렸습니다. 수치는 실제 매칭 엔진에 무작위 후보 20명 × 1,000회를 넣은 오프라인 시뮬레이션(시드 3개 모두 31~32% → 72~73%)이며, 실사용자 수락률은 아직 재지 않았습니다."
    - title: "동행 요청 하나의 길과 배포"
      note: "진한 칸이 내가 만든 규칙"
      rows:
        - label: "수락"
          tone: "after"
          steps:
            - { t: "대기", d: "10분마다 만료 배치" }
            - { t: "행 잠금 후 확정", d: "회원(id 순) → 일정", tone: "key" }
            - { t: "양쪽 완료", d: "마일리지 1회만 적립", tone: "key" }
            - { t: "평가 공개", d: "둘 다 쓰면 바로 · 아니면 7일 뒤", tone: "out" }
        - label: "배포"
          tone: "neutral"
          steps:
            - { t: "main 병합", d: "문서만 바뀌면 건너뜀" }
            - { t: "GitHub Actions", d: "SSH로 서버 접속" }
            - { t: "첫 배포 실패", d: "키 줄 끝 CR 문자", tone: "bad" }
            - { t: "CR 제거 후", d: "자동 배포 37회 성공", tone: "out" }
  architecture:
    title: "아키텍처 · 서버 한 대, 컨테이너 세 개, Open API 7곳"
    legend_team: "팀원·외부"
    groups:
      - label: "요청 경로 · AWS EC2 · Docker Compose"
        tone: "mine"
        arrows: true
        nodes:
          - { n: "브라우저", d: "Vue 3 · Leaflet" }
          - { n: "Caddy", d: "TLS · proxy", via: "HTTPS", tone: "mine" }
          - { n: "Spring Boot 4", d: "팀원과 공동 구현", via: "/api", tone: "mine" }
          - { n: "MySQL 8", d: "22 tables", via: "SQL" }
      - label: "배포"
        tone: "mine"
        arrows: true
        nodes:
          - { n: "GitHub Actions", d: "main → deploy", tone: "mine" }
          - { n: "AWS EC2", d: "Docker Compose · 컨테이너 3개", via: "SSH", tone: "mine" }
      - label: "Open API · 서버에서 내가 연동"
        tone: "mine"
        nodes:
          - { n: "Google", d: "OAuth 2.0", tone: "mine" }
          - { n: "Kakao", d: "OAuth 2.0", tone: "mine" }
          - { n: "SMTP", d: "인증 메일", tone: "mine" }
          - { n: "SSAFY GMS", d: "LLM · 챗봇", tone: "mine" }
      - label: "Open API · 브라우저 · 팀원 연동"
        tone: "team"
        nodes:
          - { n: "OSM", d: "지도 타일", tone: "team" }
          - { n: "Photon", d: "해외 장소 검색", tone: "team" }
          - { n: "Wikidata", d: "장소 보강", tone: "team" }
    mine: ["매칭 엔진 E0–E3", "동행 찾기 화면", "캐리어 챗봇", "회원·인증·소셜 로그인", "수락·완료·동시성", "평가·여행 여권", "신고·관리자", "서버 배포"]
    team: ["일정과 지도", "모집글·동행 요청", "말로 찾기·추천 문장(LLM)", "홈·모집 화면"]
  sections:
    - title: "Troubleshooting"
      points:
        - "내 조건에 맞는 사람이어도 상대가 나를 받아 줄지는 알 수 없어, 한 방향의 점수만으로는 동행 추천이 충분하지 않았습니다."
        - "정보가 없는 조건을 충족으로 처리하거나 LLM이 순위를 정하면 추천 근거를 설명하기 어려웠습니다."
        - "평가가 적을 때 한두 건으로 등급이 흔들리고, 상대의 평가를 먼저 보면 보복성 평가가 생길 수 있었습니다."
        - "요청 수락과 일정 수정이 동시에 들어오면, 이미 찬 일정에 사람이 더 들어갈 수 있었습니다."
        - "테스트가 가끔 실패했습니다. 혼자 돌리면 4번 다 통과하고, 다른 실행과 겹치면 4번 다 실패했습니다."
    - title: "해결 방법"
      points:
        - "<strong>양방향 매칭</strong> · 필수 조건 15가지를 먼저 거르고, 여행 속도·예산·관심사·시작 시간을 양쪽 관점에서 점수화한 뒤 조화평균으로 합칩니다. 한쪽만 높은 후보보다 서로 고르게 맞는 후보를 우선합니다."
        - "<strong>계산과 문장 분리</strong> · 매칭 엔진은 DB·HTTP·LLM을 호출하지 않는 순수 계산입니다. LLM은 조건 해석과 추천 이유 문장에 쓰고, 점수와 순위는 서버가 정합니다."
        - "<strong>평가와 신뢰</strong> · 동행 완료 후 7일 안에 한 번 평가합니다. 양쪽이 모두 쓰거나 기한이 지나면 공개하고, 70점 평가 5건을 사전값으로 둔 보정 점수와 평가 건수로 등급을 정합니다."
        - "<strong>운영 자동화</strong> · AWS EC2에서 Caddy·Spring Boot·MySQL을 Docker Compose로 운영하고, main 병합 시 GitHub Actions로 배포합니다. 요청 만료·모집 마감·평가 공개 작업은 반복 실행해도 결과가 같도록 구성했습니다."
        - "<strong>동시성</strong> · 수락·취소 때 회원 행을 id 작은 순으로, 그다음 일정 행을 잠갔습니다. 잠금 한 줄을 빼면 실패하는 테스트로 확인했습니다."
        - "<strong>가끔 실패하는 테스트</strong> · 실패를 따라가 보니 정해진 시각에 도는 만료 배치가 공용 테스트 DB의 모집글을 닫고 있었습니다. 테스트에서 스케줄을 끄고 테스트마다 다른 나라 코드를 쓰게 한 뒤, 겹쳐 실행 12번을 모두 통과했습니다."
        - "<strong>첫 배포 실패</strong> · GitHub Actions의 SSH 접속이 키 줄 끝의 CR 문자 때문에 실패했습니다. CR을 제거한 뒤 자동 배포가 37회 성공했습니다."
    - title: "나의 고민"
      points:
        - "<strong>모르는 정보는 어떻게 다룰 것인가</strong> · 확인할 수 없는 필수 조건은 충족으로 보지 않습니다. 비교 정보가 없는 점수 항목은 계산에서 빼고, 비교 가능한 항목이 두 개 미만이면 점수를 내지 않습니다."
        - "<strong>검증 범위</strong> · 최신 README 기준 테스트 클래스 28개를 로컬 MySQL로 실행하고, 가입부터 일정·모집·추천·요청·수락·완료·평가·여권까지 실제 관광지 데이터로 확인했습니다. 백엔드 테스트는 팀 전체 266개가 통과하고, 그중 매칭 단위 테스트 62개를 제가 썼습니다. 화면 자동화 테스트는 아직 없습니다."
        - "<strong>남은 과제</strong> · 챗봇은 마지막 검색 조건만 기억하고 조건 삭제 표현은 처리하지 못합니다. 해외 일정의 도시 정보와 관리자 신고 사유 표시를 보완해야 하며, DB 마이그레이션은 수동으로 실행합니다. 정지한 계정의 기존 토큰은 만료까지 유효하고, 실사용 지표는 아직 측정하지 못했습니다."
  takeaway:
    text: "점수 규칙을 먼저 문서로 정하고, 그 예시 점수가 테스트에서 그대로 나오는지부터 맞췄습니다. 가끔 실패하는 테스트도 ‘다시 돌리면 된다’로 넘기지 않고, 혼자·겹쳐 실행으로 재현 조건을 먼저 만든 뒤 원인을 배치와 공용 DB로 좁혔습니다."
    next: "실사용자 수락률로 E2·E3 A/B 비교, 다른 테스트 클래스의 동시 실행 안정화"
---

## 서비스 한눈에

- **일정과 모집**: 장소를 담아 일정을 만들고, 함께할 구간과 동행 인원을 정해 모집합니다.
- **동행 찾기**: 조건 입력이나 캐리어 챗봇 대화로 동행을 찾고 추천 근거를 확인합니다.
- **요청과 완료**: 요청·수락·확정·완료 흐름을 거쳐 함께한 여행을 기록합니다.
- **여행 여권**: 완료 후 서로 평가하고 등급·마일리지·스탬프와 여행 지도를 확인합니다.
- **안전과 운영**: 신고·차단, 관리자 처리, 자동 만료와 평가 공개를 지원합니다.

## 프로젝트의 변화

기존 MapMates에서 발전시켜 **너랑 갈.지도 · withYouMap**으로 배포했습니다. 현재 버전은 일정에 맞는 동행을 찾고, 여행 후 평가를 신뢰 기록으로 쌓는 흐름에 집중합니다. 저장소 이름과 기존 포트폴리오 상세 주소는 유지합니다.

## 더 보기

- [배포 서비스](https://withyoumap.letsgomin.com)
- [시연 영상](https://youtu.be/JxXsxX0VywY)
- [최신 기능·구조·역할 분담과 검증 기록](https://github.com/77romin/mapmates#readme)
