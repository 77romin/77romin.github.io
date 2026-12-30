---
arch_diagram: "/assets/img/projects/arch/cafe-menu-service.png"
arch_diagram_size: "1000x310"
title: "카페 메뉴 관리 서비스"
order: 5
featured: true
monogram: "CF"
accent: "blue"
image: "https://img.youtube.com/vi/1s7iyjXlGFQ/0.jpg"
image_alt: "카페 메뉴 관리 서비스 시연 영상 썸네일"
kind: "Full-stack · Team Project"
period: "2026.06"
role: "5인 팀 · Frontend Lead · 조율"
focus: "고객 주문 · 관리자 운영 · 실시간 상태 반영"
summary: "고객의 메뉴 주문부터 관리자의 상품·주문·재고 운영까지 하나의 흐름으로 연결한 카페 메뉴 관리 서비스입니다."
stack: ["Java 25", "Spring Boot 4", "Spring Data JPA", "Next.js 16", "React 19", "TypeScript", "MySQL 8.4", "Docker", "SSE"]
github: "https://github.com/77romin/NBE10-12-1-Team5"
video: "https://www.youtube.com/watch?v=1s7iyjXlGFQ"
case_summary:
  title: "화면을 연동하다 발견한 매출·주문 합계 오류를, 서버 집계 기준까지 추적해 수정했습니다."
  outcomes:
    - value: "주문 생성일 → 배송일"
      label: "매출 집계 기준"
      note: "일별·월별 쿼리 2개 수정 · PR #63"
    - value: "삭제 품목 제외"
      label: "주문 합계 계산"
      note: "소프트 삭제 품목을 합산에서 제외 · PR #65"
    - value: "PR 12건 병합"
      label: "본인 작성 PR"
      note: "팀 전체 병합 PR 44건"
  scope:
    - label: "내 담당"
      text: "Frontend Lead이자 프로젝트 조율. 고객·관리자 화면 설계와 구현, 매출·합계 서버 수정, 백엔드 코드 리뷰, 시연 영상."
    - label: "팀원 담당"
      text: "사용자·주문·상품 도메인, SSE 알림 서버."
  flows:
    - title: "집계와 합계를 바꾼 지점"
      note: "오후 2시 이후 주문은 다음 날 배송"
      rows:
        - label: "매출 수정 전"
          tone: "before"
          steps:
            - { t: "주문", d: "오후 2시 이후 → 다음 날 배송" }
            - { t: "매출 JPQL", d: "group by 주문 생성일" }
            - { t: "주문한 날로 집계", d: "배송 기준 매출과 어긋남", tone: "out" }
        - label: "매출 수정 후"
          tone: "after"
          steps:
            - { t: "주문", d: "오후 2시 이후 → 다음 날 배송" }
            - { t: "매출 JPQL · PR #63", d: "집계 기준을 deliveryDate로", tone: "key" }
            - { t: "배송일로 집계", d: "막대 클릭 → 세부 주문", tone: "out" }
        - label: "합계 수정 전"
          tone: "before"
          steps:
            - { t: "품목 삭제", d: "deleteDate로 소프트 삭제" }
            - { t: "합계 계산", d: "삭제한 품목까지 합산" }
            - { t: "금액이 남음", d: "지운 품목 금액이 주문 합계에 포함", tone: "out" }
        - label: "합계 수정 후"
          tone: "after"
          steps:
            - { t: "품목 삭제", d: "deleteDate로 소프트 삭제" }
            - { t: "합계 계산 · PR #65", d: "deleteDate == null인 품목만 합산", tone: "key" }
            - { t: "삭제 품목 제외", d: "남은 품목 금액만 주문 합계에 포함", tone: "out" }
    - title: "화면과 API 계약을 맞춘 지점"
      note: "코드 리뷰에서 발견 · 백엔드 4명 병렬 개발"
      rows:
        - label: "경로 수정 전"
          tone: "before"
          steps:
            - { t: "화면 요청", d: "/orders" }
            - { t: "서버 매핑", d: "/order" }
            - { t: "경로 충돌", d: "팀 컨벤션과 다르게 섞임", tone: "out" }
        - label: "경로 수정 후"
          tone: "after"
          steps:
            - { t: "컨벤션 확인", d: "리뷰에서 발견" }
            - { t: "경로 통일", d: "/order로 맞춤", tone: "key" }
            - { t: "호출 정상화", d: "화면·서버 같은 경로", tone: "out" }
        - label: "상태 수정 전"
          tone: "before"
          steps:
            - { t: "두 가지 주문 상태가 공존", d: "주문 · 배달 · 완료 · 취소 / 결제완료 · 주문확인 · 배달중 · 배달완료 · 주문취소", tone: "out" }
        - label: "상태 수정 후"
          tone: "after"
          steps:
            - { t: "하나의 상태 흐름으로 통일", d: "결제완료 → 주문확인 → 배달중 → 배달완료 / 주문취소", tone: "key" }
    - title: "결과"
      table:
        head: ["항목", "수정 전", "수정 후"]
        rows:
          - ["일별·월별 매출", "주문 생성일 기준", "배송일(deliveryDate) 기준"]
          - ["주문 합계", "삭제한 품목 금액이 남음", "삭제 품목 제외"]
          - ["집계 근거 확인", "합계 숫자만 표시", "막대 클릭 시 세부 주문 모달"]
  architecture:
    title: "아키텍처 · 프론트 1명 · 백엔드 4명"
    legend_mine: "내가 만든 부분"
    legend_team: "팀원"
    groups:
      - arrows: true
        nodes:
          - { n: "고객 · 관리자", d: "browser" }
          - { n: "Next.js 16", d: "React · TypeScript", via: "HTTPS", tone: "mine" }
          - { n: "Spring Boot 4", d: "JPA · Java 25", via: "REST · SSE", tone: "team" }
          - { n: "MySQL 8.4", d: "local · Docker Compose", via: "JPQL", tone: "team" }
    mine: ["고객 주문 화면", "관리자 상품·주문·재고·매출 화면", "매출 집계 기준 수정", "주문 합계 수정", "경로·CORS·상태 통일", "백엔드 코드 리뷰"]
    team: ["Users", "Orders·통계", "OrderProduct·SSE 알림", "Product·전역 설정"]
  sections:
    - title: "Troubleshooting"
      points:
        - "오후 2시를 기준으로 배송일이 갈리는 서비스인데, 일별·월별 매출이 주문 생성일 기준으로 집계되었습니다. 어제 주문해 오늘 배송한 상품이 어제 매출로 잡혀, 배송 기준 매출과 차트가 어긋났습니다."
        - "주문상품은 deleteDate로 소프트 삭제하는데, 합계 계산이 삭제된 품목까지 더해 품목을 지워도 주문 합계에 금액이 남았습니다."
        - "백엔드 4명이 도메인별로 병렬 개발하면서 API 경로와 엔티티 변경이 화면과 자주 어긋났습니다."
    - title: "해결 방법"
      points:
        - "<strong>집계 기준 수정 (PR #63)</strong> · 일별·월별 매출 JPQL의 select, group by, order by를 deliveryDate 기준으로 바꿨습니다."
        - "<strong>검증 데이터</strong> · 4~6월 주문 초기 데이터를 추가해 월 경계 집계를 화면과 대조했습니다. 매출 차트의 막대를 누르면 세부 주문이 모달로 열려, 집계 값과 근거를 같은 화면에서 확인할 수 있습니다."
        - "<strong>합계 수정 (PR #65)</strong> · 주문 금액을 합산하기 전에 deleteDate == null 필터를 적용했습니다."
        - "<strong>계약 맞추기 (PR #46)</strong> · 변경된 API와 엔티티를 화면에 반영하고, 컨트롤러 매핑 경로와 CORS 설정을 수정했습니다."
        - "<strong>협업</strong> · 프론트 담당이면서 백엔드 코드 리뷰와 일정 조율을 맡아, 화면과 API의 불일치를 PR 단위로 정리했습니다. 컨벤션과 다르게 /orders와 /order가 섞여 충돌하던 경로를 /order로 맞췄고, 서로 다르게 관리되던 주문 상태(주문·배달·완료·취소)를 결제완료 → 주문확인 → 배달중 → 배달완료 / 주문취소 흐름 하나로 통일했습니다."
    - title: "나의 고민"
      points:
        - "<strong>눈으로 대조한 것으로 충분한가</strong> · 집계 수정은 초기 데이터와 화면을 대조해 확인했고, 자동 테스트는 추가하지 못했습니다. 이후 프로젝트에서는 규칙을 단위 테스트로 고정했습니다(HERRAG 53개, MapMates 26개)."
        - "<strong>화면에서 해결한 것과 서버에서 해결해야 할 것</strong> · 관리자 목록의 페이지네이션은 받은 배열을 잘라 보여주는 방식이고, 서버 페이지네이션이 아닙니다."
        - "<strong>어디까지가 내 기여인가</strong> · 사용자·주문·상품 도메인과 SSE 알림 서버는 팀원이 구현했습니다. 제 기여는 화면 전체와 위 서버 수정, 코드 리뷰로 구분해 적었습니다. 학습용 프로젝트라 실사용자 운영은 없습니다."
  takeaway:
    text: "프론트 담당이었지만 숫자가 이상하면 서버 쿼리까지 내려갔습니다. 다만 화면 대조로만 확인하고 자동 테스트는 남기지 못했습니다."
    next: "집계 규칙을 자동 테스트로 고정"
---
## 프로젝트 개요

고객의 메뉴 탐색과 주문부터 관리자의 상품·주문·계정·통계 운영까지 연결한 5인 팀(프론트 1 · 백엔드 4) 풀스택 프로젝트입니다. 2026년 6월 4일부터 11일까지 8일 동안 개발했으며, 프론트엔드 설계와 구현, 백엔드 코드 리뷰와 품질 관리, 프로젝트 총괄과 시연 영상 제작을 담당했습니다.

## 고객과 관리자 기능

### 고객

- 상품 목록과 상세 조회
- 클라이언트 사이드 장바구니
- 배송지 입력과 주문 생성
- 주문 내역과 상태 조회

### 관리자

- 상품 등록·수정·삭제와 이미지 URL·재고 관리
- 주문 목록 조회, 상태 변경과 취소
- 사용자 정보 조회·수정·삭제
- 일별·월별 매출 차트와 판매량 상위 원두 조회
- 신규 주문 SSE 실시간 알림

## 핵심 비즈니스 규칙

오후 2시 이전 주문은 당일, 이후 주문은 다음 날 배송되도록 자동 계산합니다. 주문 상태는 `PENDING → PROCESSING → SHIPPED → DELIVERED` 순서로 전이하며, 취소는 `PENDING` 상태에서만 허용합니다. 주문을 취소하면 포함된 상품의 재고를 자동으로 복원합니다.

사용자·주문·주문상품은 즉시 삭제하지 않고 `deleteDate`를 이용해 소프트 삭제합니다. 사용자를 삭제할 때는 기존 이메일을 별도로 보존하고 원래 필드를 비워 재가입 가능성을 유지합니다.

## 시스템 구성

프론트엔드는 Next.js 16, React 19와 TypeScript로 구성했고, 백엔드는 Spring Boot 4 REST API와 Spring Data JPA를 사용했습니다. MySQL 8.4는 Docker Compose로 실행하며 H2 인메모리 데이터베이스로 테스트를 분리했습니다. API 계약은 SpringDoc OpenAPI와 Swagger UI로 확인할 수 있습니다.

## 담당과 협업

고객 주문 화면과 관리자 대시보드의 구조와 사용자 흐름을 설계하고 구현했습니다. 동시에 백엔드 코드 리뷰와 품질 기준을 관리하고, 프론트엔드와 API 일정이 어긋나지 않도록 팀 작업을 조율했습니다.
