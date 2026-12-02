---
title: "MapMates"
order: 0
home_order: 1
featured: true
monogram: "MM"
accent: "amber"
image: "/assets/img/projects/mapmates-explore.jpg"
image_alt: "MapMates 지도 탐색: 장소 사진이 지도 위 핀으로 표시된 화면"
kind: "Full-stack · Team Project"
period: "2026.11"
role: "Frontend / Backend Developer"
focus: "AI 코스 추천 · 동선 최적화 · 지도 탐색"
summary: "지도에서 찾은 장소로 여행 계획을 세우고 동행을 구하는 서비스입니다. AI 추천을 장소 목록에서 하루 일정으로 바꿨습니다."
stack: ["Java", "Spring Boot 4", "Spring AI", "MyBatis", "MySQL", "Vue 3", "Vite", "FastAPI", "Chroma", "RAG", "Kakao Maps API", "TourAPI"]
github: "https://github.com/77romin/mapmates"
static_readme: true
case_summary:
  title: "AI가 만들던 ‘하루에 다닐 수 없는 일정’을, 서버의 규칙 편성과 동선 최적화로 잡았습니다."
  outcomes:
    - value: "3 → 5곳"
      label: "하루 볼거리 · 1박 2일, 보통 밀도"
      note: "하루 일정 틀을 넣기 전과 후"
    - value: "1 → 2끼"
      label: "하루 식사"
      note: "점심과 저녁을 정해진 자리에 배치"
    - value: "26개 통과"
      label: "코스 편성 규칙 단위 테스트"
      note: "AI의 장소 선택은 검증 범위 밖"
  sections:
    - title: "Troubleshooting"
      points:
        - "AI가 관광 데이터에서 장소를 직접 고르게 하자, 거리와 지역을 고려하지 않아 하루에 다닐 수 없는 코스가 섞였습니다."
        - "2박 3일을 요청해도 장소 목록만 나왔습니다. 전체가 8곳에서 막혀 있어 일수가 늘수록 하루 일정이 얇아졌고, 날짜 배치와 방문 순서는 사용자가 직접 해야 했습니다."
        - "외부 경로 API(OSRM)가 느리거나 실패하면 플랜 화면 전체가 멈출 수 있었습니다."
        - "게시글을 다시 열 때마다 조회수가 올랐습니다."
    - title: "해결 방법"
      points:
        - "<strong>책임 분리</strong> · AI는 조건 정리와 문장만 맡고, 데이터 조회와 순서 계산은 Spring AI Tool로 서버가 수행합니다. 서버에 등록된 장소만 조회하므로 없는 장소가 만들어지지 않습니다."
        - "<strong>규칙 편성</strong> · 하루를 오전, 점심, 오후, 저녁 순서의 틀로 짜고, 일정 밀도에 따라 하루 볼거리를 3·5·6곳으로 정했습니다. 하루 이동이 직선 25km를 넘으면 가장 동떨어진 곳을 다른 날로 옮기거나 뺍니다. 이 규칙은 단위 테스트 26개로 고정했습니다."
        - "<strong>동선 최적화</strong> · 12곳 이하는 비트마스크 DP(Held-Karp)로 최적해를 구하고, 그보다 많으면 최근접 이웃과 2-opt로 근사해를 구합니다. 12곳 기준 순열 11! = 39,916,800가지를 DP 상태 12 × 2¹² = 49,152개로 줄인 계산입니다."
        - "<strong>외부 API 격리</strong> · 연결 5초, 응답 15초 타임아웃을 두고 경로 결과를 캐시했습니다. 실패는 502로 바꿔 안내합니다."
        - "<strong>조회수 중복 방지</strong> · ConcurrentHashMap.compute로 동시 요청에도 같은 사용자는 24시간에 한 번만 집계합니다."
    - title: "나의 고민"
      points:
        - "<strong>AI에게 어디까지 맡길 것인가</strong> · 고르는 일을 맡기자 추천은 다양해졌지만, 하루에 다닐 수 있는 일정인지는 AI가 챙기지 않았습니다. 그래서 고르는 일은 AI에게 두고, 거리와 순서 같은 제약은 규칙으로 옮겼습니다."
        - "<strong>눈으로 확인한 규칙을 믿어도 되는가</strong> · 규칙을 눈으로만 확인하던 동안에는 넣었다고 생각한 카페 구분이 실제로는 없다는 것을 뒤늦게 알았습니다. 테스트를 붙인 뒤로는 규칙을 바꾸면 무엇이 달라지는지 바로 확인합니다. 다만 수치는 편성 규칙에서 계산한 값이고, AI가 실제로 고르는 장소의 품질은 검증하지 못했습니다."
        - "<strong>서버가 여러 대가 되면</strong> · 조회 기록과 경로 캐시가 서버 메모리에 있어 재시작하면 초기화됩니다. 서버가 늘어나면 Redis 같은 공용 저장소가 필요합니다."
        - "<strong>아직 남은 것</strong> · AI 코스의 이동 거리는 직선 기준이고, 카페와 음식점을 구분하지 않으며, 컨트롤러·DAO 통합 테스트는 작성하지 못했습니다."
---

## 서비스 한눈에

- **지도 탐색**: 장소 사진이 지도 위 핀으로 표시됩니다.
- **플랜 보드**: 일차별 일정과 구간별 거리·시간을 봅니다.
- **메이트 찾기**: 여행 계획을 공개하고 동행을 모집합니다.
- **AI 길잡이**: 조건을 말하면 일차별 코스를 짜고, 그대로 플랜으로 만듭니다.

## 코스 추천: 하루 일정 틀을 넣기 전과 후

장소 수를 직접 말하지 않고 보통 밀도로 요청한 경우입니다.

| 요청 | 하루 볼거리 | 하루 식사 |
| --- | --- | --- |
| 당일 | 3 → 5곳 | 1 → 2끼 |
| 1박 2일 | 3 → 5곳 | 1 → 2끼 |
| 2박 3일 | 2 → 5곳 | 3일 중 2일만 1끼 → 2끼 |

이전 방식은 전체가 8곳에서 막혀 있어, 일수가 늘수록 하루가 얇아졌습니다.

## 그 밖에 고친 것

- 게시글을 다시 열 때마다 조회수가 오르는 문제를 발견해, 같은 사용자는 24시간에 한 번만 집계하도록 고쳤습니다. 기록을 서버 메모리에 두므로 서버를 다시 띄우면 초기화됩니다.

## 더 보기

- [변경 전후 비교와 검증 방법](https://github.com/77romin/mapmates/blob/main/back/docs/AI_COURSE_VERIFICATION.md)
- [GitHub README](https://github.com/77romin/mapmates#readme)
