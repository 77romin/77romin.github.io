---
arch_diagram: "/assets/img/projects/arch/weary.png"
arch_diagram_size: "1040x310"
title: "!WEARy"
order: 1
featured: true
monogram: "WY"
accent: "violet"
image: "https://raw.githubusercontent.com/77romin/weary/main/docs/images/weary-onboarding-closet.png"
image_alt: "!WEARy 개인 옷장 기능을 소개하는 온보딩 화면"
image_fit: "contain"
kind: "iOS · Fashion Platform"
period: "2026.09"
role: "iOS Developer"
focus: "로컬 우선 데이터 · 온디바이스 비전 · 커뮤니티"
summary: "매일의 착장을 기록하고 옷의 활용도 확인, 스타일 공유와 중고거래까지 연결하는 iOS 패션 플랫폼입니다."
stack: ["SwiftUI", "SwiftData", "AVFoundation", "Apple Vision", "MapKit", "Supabase", "PostgreSQL", "Realtime"]
github: "https://github.com/77romin/weary"
case_summary:
  title: "개인 옷장은 기기에 두고, 공개하기로 한 것만 서버로 보냅니다."
  outcomes:
    - value: "기기 내 보관"
      label: "개인 옷장 · 비공개 착장"
      note: "SwiftData"
    - value: "온디바이스 처리"
      label: "착장 후보 추천"
      note: "사진과 특징값을 서버로 보내지 않음"
    - value: "정확도 미검증"
      label: "추천은 가벼운 PoC"
      note: "동의받은 별도 데이터셋으로 검증 필요"
  flows:
    - title: "데이터가 머무는 곳"
      place: "architecture"
      note: "진한 칸이 경계를 지키는 지점"
      rows:
        - label: "기기 안"
          tone: "neutral"
          steps:
            - { t: "옷 · 비공개 착장 · 착용 통계", d: "SwiftData에 보관" }
            - { t: "착장 후보 추천", d: "Apple Vision 특징값·인체 포즈 · 온디바이스", tone: "key" }
            - { t: "사용자가 후보 확정", d: "자동으로 확정하지 않음", tone: "out" }
        - label: "서버"
          tone: "after"
          steps:
            - { t: "공개하기로 한 것만 전송", d: "게시물 · 매물 · 채팅" }
            - { t: "Supabase", d: "Auth · PostgreSQL RLS·RPC·Trigger로 권한 집행", tone: "key" }
            - { t: "피드 · 마켓 · 채팅", d: "조회 결과는 로컬 캐시", tone: "out" }
      caption: "추천은 가벼운 PoC이고 실제 정확도는 검증하지 못했습니다."
  sections:
    - title: "Troubleshooting"
      points:
        - "옷장과 착장 사진은 개인적인 데이터인데, 커뮤니티와 중고거래에는 서버가 필요했습니다. 어디까지 서버로 보낼지 경계를 정해야 했습니다."
        - "촬영한 착장을 옷장의 옷과 연결해야 했지만, 사진을 서버로 보내지 않고 처리해야 했습니다."
        - "피드, 매물, 채팅은 여러 사용자가 함께 쓰므로 접근 권한과 데이터 무결성을 앱 코드에만 맡길 수 없었습니다."
        - "커뮤니티와 거래를 열면 신고, 차단, 탈퇴 같은 운영 흐름이 함께 필요했습니다."
    - title: "해결 방법"
      points:
        - "<strong>로컬 우선 저장</strong> · 옷, 구매 정보, 비공개 착장, 착용 통계는 SwiftData에, 피드와 마켓 조회 결과는 로컬 캐시에 둡니다. 사용자가 공개하기로 한 게시물·매물·채팅만 Supabase로 보냅니다."
        - "<strong>온디바이스 추천</strong> · Apple Vision 특징값과 인체 포즈로 머리·상체·하체·발·가방 위치를 잡아 카테고리를 보수적으로 고르고, 최종 후보는 사용자가 확정합니다."
        - "<strong>서버에서 권한 집행</strong> · Supabase Auth와 PostgreSQL RLS·RPC·Trigger로 사용자별 접근 권한과 무결성을 서버에서 지킵니다."
        - "<strong>운영 흐름</strong> · 신고·차단, 콘텐츠 숨김, 기간 제한과 정지, 이의 제기, 탈퇴 시 데이터 삭제를 제품 범위에 넣었습니다."
        - "<strong>검증</strong> · Swift Testing과 XCTest, Supabase 실서버 통합 테스트로 핵심 동작을 확인합니다."
    - title: "나의 고민"
      points:
        - "<strong>추천을 얼마나 믿어도 되는가</strong> · 지금 방식은 범용 의류 탐지 모델이 아닌 가벼운 PoC이고, 실제 정확도는 검증하지 못했습니다. 그래서 자동으로 확정하지 않고 사용자가 고르게 했습니다."
        - "<strong>오프라인에서 어디까지 되어야 하는가</strong> · 네트워크가 없어도 개인 옷장과 착장은 쓸 수 있지만, 공개 피드와 거래는 서버 연결이 필요합니다."
        - "<strong>아직 남은 것</strong> · 소셜 로그인은 진입 화면까지만 있고, 공급자별 운영 설정은 따로 마쳐야 합니다."
  takeaway:
    text: "개인 데이터는 기기에 두고, 공개하기로 한 것만 서버로 보내는 경계를 먼저 정했습니다. 권한과 무결성은 앱 코드가 아니라 서버에서 지키게 했습니다."
    next: "동의받은 별도 데이터셋으로 추천 정확도 검증"
---
## 제품 개요

!WEARy는 **개인 옷장 관리, 패션 커뮤니티, 패션 중고거래**를 하나의 사용자 흐름으로 연결한 iOS 패션 플랫폼 프로토타입입니다. 옷 사진과 구매 정보를 기록하고 실제 착용 횟수와 1회당 착용 비용을 확인한 뒤, 착장을 공유하거나 활용도가 낮은 옷을 판매할 수 있도록 설계했습니다.

개인 옷장과 비공개 착장은 기기에 보관하고, 사용자가 공개하기로 결정한 게시물·매물·채팅만 서버로 전송하는 로컬 우선 구조를 사용합니다.

## 주요 사용자 경험

- 옷 사진의 배경 제거, 브랜드·카테고리·사이즈·구매일·가격 관리
- 카메라와 사진 보관함을 이용한 착장 기록, 월간 캘린더와 날짜별 착장 조회
- 착용 횟수와 원 단위 1회당 착용 비용 계산
- 실제 착장 중심 피드, 아이템 연결, 좋아요·댓글·북마크·팔로우
- 옷장 데이터를 활용한 판매 글 작성, 관심 등록, 거래 상태와 1:1 채팅
- MapKit 검색과 핀을 이용한 만날 장소 지정

## 온디바이스 착장 후보 추천

Apple Vision 특징값과 인체 포즈 정보를 이용해 촬영한 착장에서 옷장 후보를 추천합니다. 머리·상체·하체·발·가방 위치를 기준으로 카테고리를 보수적으로 선택하고, 사용자가 최종 후보를 확정하는 Human-in-the-loop 방식으로 구성했습니다.

사진과 특징값은 서버로 전송하지 않으며, 추천 실험실에서 처리 시간·캐시·입력 품질을 확인할 수 있습니다. 현재 방식은 범용 의류 탐지 모델이 아닌 가벼운 PoC로, 실제 정확도는 동의받은 별도 데이터셋으로 검증해야 합니다.

## 데이터와 보안 설계

| 데이터 범위 | 저장 위치 | 예시 |
| --- | --- | --- |
| 개인 데이터 | SwiftData | 옷, 구매 정보, 비공개 착장, 착용 통계 |
| 재생성 가능한 데이터 | 로컬 캐시 | 피드와 마켓 조회 결과 |
| 공개 확정 데이터 | Supabase | 프로필, 게시물, 관계, 매물, 채팅, 운영 기록 |

Supabase Auth와 PostgreSQL RLS·RPC·Trigger로 사용자별 접근 권한과 데이터 무결성을 서버에서 집행합니다. 신고·차단, 콘텐츠 숨김, 기간 제한과 정지, 이의 제기와 탈퇴 시 데이터 삭제 흐름도 제품 범위에 포함했습니다.

## 검증과 현재 경계

Swift Testing과 XCTest, Supabase 실서버 통합 테스트로 핵심 동작을 확인합니다. 네트워크가 없어도 개인 옷장과 착장을 사용할 수 있지만, 공개 피드와 거래 기능은 서버 연결이 필요합니다. 소셜 로그인은 진입 UI를 포함하며 공급자별 운영 설정은 별도로 완료해야 합니다.
