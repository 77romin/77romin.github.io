---
arch_diagram: "/assets/img/projects/arch/triproute.png"
arch_diagram_size: "1000x540"
title: "TripRoute"
order: 4
featured: true
monogram: "TR"
accent: "lime"
image: "https://raw.githubusercontent.com/77romin/trip-route/main/public/screenshots/02-demo-route.jpg"
image_alt: "TripRoute 파리 여행 데모의 날짜별 장소와 지도 동선"
kind: "Web · Travel Planner"
period: "2026.03"
role: "Full-stack Developer"
focus: "동선 시각화 · 원클릭 복사 · 지역별 랭킹"
summary: "여행 동선을 직접 설계하고 지도에서 확인하며, 다른 사용자의 검증된 여행 계획을 복사해 활용할 수 있는 여행 플래너이자 커뮤니티입니다."
stack: ["Next.js 16", "TypeScript", "Tailwind CSS", "Framer Motion", "Supabase", "PostgreSQL", "Google Maps API", "Vercel"]
github: "https://github.com/77romin/trip-route"
demo: "https://triproute.vercel.app/"
case_summary:
  title: "하루 동안 만들며 부딪힌 지도·데이터·배포 문제를 하나씩 풀었습니다."
  outcomes:
    - value: "1일"
      label: "기획부터 배포까지"
      note: "데이터베이스 설계 · UI 구현 · Vercel 배포"
    - value: "5가지"
      label: "이동 경로 방식"
      note: "자동차 · 대중교통 · 자전거 · 도보 · 직선"
    - value: "로그인 없이 체험"
      label: "파리 4박 5일 데모"
      note: "저장과 공개 범위 관리는 Google 로그인 후"
  flows:
    - title: "경로 계산 · 전과 후"
      rows:
        - label: "개선 전"
          tone: "before"
          steps:
            - { t: "대중교통 모드", d: "경유지 제한" }
            - { t: "여러 장소를 한 번에 계산 불가" }
            - { t: "목록과 지도 불일치", d: "장소 순서를 바꾸면 경로가 서로 맞지 않음", tone: "out" }
        - label: "개선 후"
          tone: "after"
          steps:
            - { t: "장소 순서 변경" }
            - { t: "구간별로 나눠 계산", d: "순서를 바꾸면 즉시 재계산", tone: "key" }
            - { t: "계산할 수 없는 구간", d: "직선으로 대체" }
            - { t: "목록과 지도 일치", tone: "out" }
      caption: "직선으로 대체한 구간은 실제 이동 경로가 아닙니다."
  architecture:
    title: "아키텍처"
    legend_mine: "직접 풀어야 했던 지점"
    groups:
      - arrows: true
        nodes:
          - { n: "브라우저", d: "데모는 로그인 없이" }
          - { n: "Next.js 16", d: "TypeScript · Vercel 배포", tone: "mine" }
          - { n: "Supabase", d: "PostgreSQL · Google 로그인", tone: "mine" }
      - label: "외부 API"
        nodes:
          - { n: "Google Maps API", d: "지도 · 이동 경로 5가지", tone: "mine" }
  sections:
    - title: "Troubleshooting"
      points:
        - "대중교통 모드에는 경유지 제한이 있어 여러 장소를 한 번에 경로로 계산할 수 없었습니다."
        - "장소 순서를 바꾸면 목록과 지도의 경로가 서로 맞지 않았습니다."
        - "useMemo가 조건부로 실행되어 React Hooks 순서 오류가 났습니다."
        - "Supabase에 지역 컬럼이 빠져 있었고 스키마 캐시 오류가 났습니다."
        - "배포한 뒤 500 오류와 로그인 실패가 발생했습니다."
    - title: "해결 방법"
      points:
        - "<strong>경로 계산</strong> · 대중교통은 구간별로 나눠 계산하고, 계산할 수 없으면 직선으로 대체합니다."
        - "<strong>목록과 지도 일치</strong> · 순서를 바꾸면 경로를 즉시 다시 계산합니다."
        - "<strong>Hooks 순서</strong> · 조건부 useMemo 실행을 제거했습니다."
        - "<strong>스키마</strong> · 누락된 지역 컬럼을 마이그레이션하고 스키마 캐시 오류를 해결했습니다."
        - "<strong>배포 설정</strong> · Vercel 환경변수와 Supabase·Google OAuth 리디렉션을 정비했습니다."
    - title: "나의 고민"
      points:
        - "<strong>무엇을 좋은 여행 계획으로 볼 것인가</strong> · 랭킹은 좋아요보다 복사 횟수를 우선하고, 동률일 때 좋아요 수를 비교합니다. 보기 좋은 계획보다 다음 여행의 출발점으로 다시 쓰인 계획을 위에 두었습니다."
        - "<strong>로그인 전에 무엇을 보여줄 것인가</strong> · 로그인하지 않아도 데모 여행과 핵심 기능을 써 볼 수 있게 했습니다."
        - "<strong>직선으로 대체한 경로</strong> · 직선은 실제 이동 경로가 아니라는 한계가 있습니다."
  takeaway:
    text: "하루 안에 기획부터 배포까지 마치면서, 지도·데이터·배포에서 막힌 지점을 원인별로 하나씩 풀었습니다."
---
## 프로젝트 개요

TripRoute는 직접 만든 여행 동선을 Google Maps에서 확인하고, 다른 사용자의 검증된 여행 계획을 참고하거나 그대로 복사해 활용하는 여행 플래너이자 커뮤니티입니다. 기획, 데이터베이스 설계, UI 구현과 Vercel 배포까지 하루 동안 완성했습니다.

로그인하지 않아도 파리 4박 5일 데모와 핵심 기능을 체험할 수 있으며, Google 계정으로 로그인하면 여행을 저장하고 공개 범위를 관리할 수 있습니다.

## 지도와 여행 계획

- 자동차·대중교통·자전거·도보·직선 이동 경로 지원
- 기본·위성·하이브리드·지형 지도 레이어 전환
- 날짜별 장소와 경로를 서로 다른 색으로 구분
- Google Places Autocomplete와 지도 더블클릭으로 장소 추가
- Framer Motion 드래그 앤 드롭으로 방문 순서 변경
- 장소별 카테고리, 메모, 체류시간과 Day 단위 일정 관리

## 공유와 발견

- 여행 계획 공개·비공개 설정
- 다른 사용자의 일정을 내 여행으로 원클릭 복사
- 좋아요와 지역별 인기 여행 루트 랭킹
- 대분류·중분류·소분류 지역 필터
- 나의 지도, 최고의 지도, 전체 여행 지도와 사용 가이드 페이지

랭킹은 복사 횟수를 우선하고, 동률일 때 좋아요 수를 비교합니다. 여행 계획을 단순히 보여주는 데서 그치지 않고 실제 다음 여행의 출발점으로 재사용할 수 있게 했습니다.

## 기술적 설계

Next.js 16 App Router와 TypeScript로 화면을 구성하고, Supabase Auth·PostgreSQL·RLS·Realtime으로 인증과 데이터 접근을 관리했습니다. 지도 탐색은 Google Maps JavaScript, Places, Directions와 Geocoding API를 역할별로 연동했습니다.

## 문제 해결

- 대중교통 모드의 경유지 제한을 구간별 계산 또는 직선 폴백으로 처리했습니다.
- 장소 순서 변경 시 경로를 즉시 다시 계산해 목록과 지도의 불일치를 해결했습니다.
- 조건부 `useMemo` 실행을 제거해 React Hooks 순서 오류를 수정했습니다.
- 누락된 Supabase 지역 컬럼을 마이그레이션하고 스키마 캐시 오류를 해결했습니다.
- Vercel 환경변수와 Supabase·Google OAuth 리디렉션을 정비해 배포 후 500 오류와 로그인 실패를 해결했습니다.
