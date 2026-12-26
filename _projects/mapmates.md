---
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
  sections:
    - title: "Troubleshooting"
      points:
        - "내 조건에 맞는 사람이어도 상대가 나를 받아 줄지는 알 수 없어, 한 방향의 점수만으로는 동행 추천이 충분하지 않았습니다."
        - "정보가 없는 조건을 충족으로 처리하거나 LLM이 순위를 정하면 추천 근거를 설명하기 어려웠습니다."
        - "평가가 적을 때 한두 건으로 등급이 흔들리고, 상대의 평가를 먼저 보면 보복성 평가가 생길 수 있었습니다."
    - title: "해결 방법"
      points:
        - "<strong>양방향 매칭</strong> · 필수 조건 15가지를 먼저 거르고, 여행 속도·예산·관심사·시작 시간을 양쪽 관점에서 점수화한 뒤 조화평균으로 합칩니다. 한쪽만 높은 후보보다 서로 고르게 맞는 후보를 우선합니다."
        - "<strong>계산과 문장 분리</strong> · 매칭 엔진은 DB·HTTP·LLM을 호출하지 않는 순수 계산입니다. LLM은 조건 해석과 추천 이유 문장에 쓰고, 점수와 순위는 서버가 정합니다."
        - "<strong>평가와 신뢰</strong> · 동행 완료 후 7일 안에 한 번 평가합니다. 양쪽이 모두 쓰거나 기한이 지나면 공개하고, 70점 평가 5건을 사전값으로 둔 보정 점수와 평가 건수로 등급을 정합니다."
        - "<strong>운영 자동화</strong> · AWS EC2에서 Caddy·Spring Boot·MySQL을 Docker Compose로 운영하고, main 병합 시 GitHub Actions로 배포합니다. 요청 만료·모집 마감·평가 공개 작업은 반복 실행해도 결과가 같도록 구성했습니다."
    - title: "나의 고민"
      points:
        - "<strong>모르는 정보는 어떻게 다룰 것인가</strong> · 확인할 수 없는 필수 조건은 충족으로 보지 않습니다. 비교 정보가 없는 점수 항목은 계산에서 빼고, 비교 가능한 항목이 두 개 미만이면 점수를 내지 않습니다."
        - "<strong>검증 범위</strong> · 최신 README 기준 테스트 클래스 28개를 로컬 MySQL로 실행하고, 가입부터 일정·모집·추천·요청·수락·완료·평가·여권까지 실제 관광지 데이터로 확인했습니다. 화면 자동화 테스트는 아직 없습니다."
        - "<strong>남은 과제</strong> · 챗봇은 마지막 검색 조건만 기억하고 조건 삭제 표현은 처리하지 못합니다. 해외 일정의 도시 정보와 관리자 신고 사유 표시를 보완해야 하며, DB 마이그레이션은 수동으로 실행합니다."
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
