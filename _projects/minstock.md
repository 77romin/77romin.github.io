---
arch_diagram: "/assets/img/projects/arch/minstock.png"
arch_diagram_size: "1000x540"
title: "Minstock"
order: 2
home_order: 2
featured: true
monogram: "MS"
accent: "blue"
image: "https://raw.githubusercontent.com/77romin/minstock/main/docs/images/dashboard.png"
image_alt: "Minstock 통합 자산 현황 터미널 대시보드"
kind: "Go · Terminal UI"
period: "2026.08–10"
role: "1인 개발 · Codex 활용"
focus: "멀티 증권사 통합 · 빠른 로딩 · 자격증명 보호"
summary: "증권사·뉴스·공시 Open API 5곳을 공통 모델로 묶어, 국내·미국주식 자산을 하나의 터미널에서 조회하는 Go 기반 조회 전용 TUI입니다."
stack: ["Go", "Bubble Tea", "Lip Gloss", "SQLite", "REST API", "OAuth", "go-keyring"]
github: "https://github.com/77romin/minstock"
case_summary:
  title: "모든 API 응답을 기다리던 첫 화면을, 캐시 우선·단계적 갱신 구조로 분리했습니다."
  outcomes:
    - value: "0.527ms"
      label: "캐시 화면 준비"
      note: "이전에는 전체 동기화 5.81s 뒤에 첫 화면 표시"
    - value: "1.024s"
      label: "최신 잔고 반영"
      note: "시세·분석 보강 3.388s는 화면 표시 뒤 백그라운드"
    - value: "5곳"
      label: "하나의 화면으로 묶은 Open API"
      note: "키움 · NH · NAVER · Open DART · Alpha Vantage"
    - value: "실계좌 1회 측정"
      label: "2026-08-27 · 보유 종목 현재가 14개"
      note: "반복 벤치마크가 아니며 개선율은 계산하지 않음"
  flows:
    - title: "첫 화면 로딩 · 전과 후"
      note: "2026-08-27 실계좌 1회 측정"
      rows:
        - label: "개선 전"
          tone: "before"
          steps:
            - { t: "앱 시작" }
            - { t: "전체 동기화", d: "잔고·환율·시세·분석을 모두 호출" }
            - { t: "5.81s 뒤 첫 화면", d: "그동안 빈 화면 · API 하나가 느리면 전체 지연", tone: "out" }
        - label: "개선 후"
          tone: "after"
          steps:
            - { t: "① SQLite 스냅샷", d: "마지막 정상 화면 · 준비 0.527ms", tone: "key" }
            - { t: "② 최신 잔고·보유종목·환율", d: "1.024s에 반영", tone: "key" }
            - { t: "③ 종목별 시세·분석", d: "3.388s · 화면 표시 뒤 백그라운드" }
            - { t: "도착하는 대로 교체", d: "실시간·캐시·혼합 상태와 기준 시각 표시", tone: "out" }
      caption: "전체 최신화 시간을 줄인 것이 아니라 표시 시점을 분리한 것입니다. 반복 벤치마크가 아니어서 개선율은 계산하지 않았습니다."
    - title: "재실행 시 화면이 채워지는 시간"
      note: "2026-08-27 실계좌 1회 측정"
      bars:
        - { label: "변경 전 · 전부 끝나야 표시", value: "5.81초", pct: 100, tone: "before" }
        - { label: "변경 후 · 캐시 화면", value: "0.527ms", pct: 0, tone: "after" }
        - { label: "최신 계좌로 교체", value: "1.024초", pct: 18, tone: "after" }
        - { label: "시세 14개·분석 보강", value: "3.388초", pct: 58 }
      caption: "보강 단계는 화면을 막지 않고 뒤에서 채웁니다. 첫 실행의 전체 최신화 시간은 비슷합니다."
    - title: "어댑터로 연동한 Open API 5곳"
      place: "solution"
      note: "화면은 공통 모델만, 증권사 응답은 어댑터 안에"
      table:
        head: ["Open API", "가져오는 것", "다르게 다룬 제약"]
        rows:
          - ["키움 Kiwoom REST", "국내·미국 시세 · 급등", "8050 · 등록 안 된 공인 IP"]
          - ["NH NAMUH PLUG", "국내·해외 잔고", "IGW42903 한도 초과 → 응답 공유 · 2026.09 명세 변경 반영"]
          - ["NAVER API HUB", "국내 뉴스", "–"]
          - ["Open DART", "공시 90일", "–"]
          - ["Alpha Vantage", "미국 뉴스·배당", "무료 하루 25회 → 24시간 캐시"]
      caption: "개인 도구라 사용자는 저 한 명이고, 투자 추천 기능이 아닙니다."
  architecture:
    title: "아키텍처 · 화면은 공통 모델만, 증권사 응답은 어댑터 안에"
    legend_mine: "내가 연동한 Open API"
    groups:
      - arrows: true
        nodes:
          - { n: "터미널", d: "keyboard · vim" }
          - { n: "Bubble Tea", d: "Model–Update–View", via: "TUI" }
          - { n: "Service", d: "공통 도메인", via: "ports" }
      - label: "LOCAL"
        nodes:
          - { n: "SQLite", d: "스냅샷 · 캔들" }
          - { n: "Keychain", d: "키 · 토큰" }
      - label: "Open API · REST / OAuth 어댑터 5개"
        tone: "mine"
        nodes:
          - { n: "Kiwoom REST", d: "국내 · 미국 · 급등", tone: "mine" }
          - { n: "NAMUH PLUG", d: "국내 · 해외 잔고", tone: "mine" }
          - { n: "NAVER API HUB", d: "국내 뉴스", tone: "mine" }
          - { n: "Open DART", d: "공시 90일", tone: "mine" }
          - { n: "Alpha Vantage", d: "미국 뉴스 · 배당", tone: "mine" }
  sections:
    - title: "Troubleshooting"
      points:
        - "증권사마다 인증 방식, 응답 형식, 통화, 종목 식별 체계가 달라 한 화면에서 비교하기 어려웠습니다."
        - "모든 시세·분석 호출이 끝난 뒤에야 화면을 그려 첫 표시까지 5.81초가 걸렸고, 그동안은 빈 화면이었습니다. 외부 API 하나가 느리거나 실패하면 화면 전체가 늦어졌습니다."
        - "5초 자동 갱신이 초기 로딩과 겹쳤고, 잔고와 보유 종목을 얻으려고 같은 API를 중복 호출했습니다."
        - "연결이 안 되는 원인이 API마다 달랐습니다. 키움 8050은 등록되지 않은 공인 IP, NH IGW42903은 같은 잔고 API를 두 번 불러 생긴 한도 초과였고, NH는 2026년 9월 명세 변경으로 aly_qut_cd가 필수가 됐습니다."
        - "실계좌를 다루므로 자격증명 보관, 호출 제한, 잘못된 주문 요청의 위험을 함께 다뤄야 했습니다."
    - title: "해결 방법"
      points:
        - "<strong>공통 도메인</strong> · 증권사 응답을 Account, Balance, Position, Symbol, Candle로 변환하고, 서비스는 포트 인터페이스에만 의존합니다. 공급자별 변경은 어댑터 안에 격리했습니다."
        - "<strong>3단계 로딩</strong> · SQLite 스냅샷으로 마지막 정상 화면을 먼저 보여주고, 최신 잔고·보유종목·환율, 종목별 시세·분석 순서로 도착하는 대로 교체합니다."
        - "<strong>API 호출 정리</strong> · NH 응답을 캐시로 공유해 중복 호출을 없애고, 401에서만 토큰을 갱신해 429 뒤에 추가 요청이 이어지지 않게 했습니다. Alpha Vantage는 무료 한도가 하루 25회라 24시간 캐시하고, NH 토큰은 만료까지 재사용해 재발급 알림 반복을 없앴습니다."
        - "<strong>조회 전용 경계</strong> · 주문 포트를 제외하고, 허용된 조회 API와 경로 조합만 요청합니다. 요청 제한과 타임아웃을 적용했습니다."
        - "<strong>자격증명 보호</strong> · 키와 토큰은 OS 키링에 저장하고 저장 직후 다시 조회해 검증합니다. 진단 출력에서는 비밀값을 제외합니다."
        - "<strong>정확성</strong> · 금액과 수익률은 decimal로 계산하고, httptest 모의 서버로 API 계약을 회귀 검증합니다."
    - title: "나의 고민"
      points:
        - "<strong>마지막 값을 먼저 보여줘도 되는가</strong> · 빠른 화면만큼 데이터가 언제 갱신됐는지 전달하는 것도 중요했습니다. 실시간·캐시·혼합 상태와 기준 시각을 표시해, 사용자가 값의 기준을 판단할 수 있게 했습니다."
        - "<strong>빨라졌다고 말해도 되는가</strong> · 전체 최신화에 걸리는 시간 자체를 줄인 것이 아니라 표시 시점을 분리한 것입니다. 캐시 준비 시간은 렌더링 완료 시간과도 다릅니다. 그래서 개선율은 계산하지 않았습니다."
        - "<strong>1회 측정을 근거로 삼아도 되는가</strong> · 수치는 실계좌에서 한 번 잰 값이고 반복 벤치마크가 아닙니다. 측정 스크립트로 반복 측정하는 것이 다음 단계입니다."
        - "<strong>실계좌 도구의 범위</strong> · 잘못된 주문 요청의 위험을 막는 방법으로, 주문 기능을 실행 경로에서 아예 빼고 조회 전용으로 두었습니다."
  takeaway:
    text: "연결이 안 될 때 키 문제로 단정하지 않고, 응답 본문과 공식 명세로 원인을 나눴습니다. IP 등록, 호출 한도, 명세 변경이 각각 다른 오류였습니다."
    next: "첫 실행의 전체 최신화 시간 줄이기"
---
## 프로젝트 개요

Minstock은 NH투자증권과 키움증권의 국내·미국주식 자산을 한 화면에서 확인하는 Go 기반 조회 전용 TUI입니다. 증권사마다 다른 인증, 시장, 통화와 종목 식별 체계를 공통 모델로 정규화하고 자산 조회부터 차트 탐색까지 키보드만으로 이어지게 했습니다.

실제 API 연결뿐 아니라 모의 서버와 자격증명 없는 데모 모드를 제공해 계좌 정보 없이도 전체 흐름을 확인할 수 있습니다.

## 핵심 구현

- 서로 다른 응답을 `Account`, `Balance`, `Position`, `Symbol`, `Candle` 공통 도메인으로 변환
- SQLite 스냅샷을 먼저 복원한 뒤 계좌·환율·시세·분석을 단계적으로 갱신
- 티커·종목코드·한글/영문 종목명 기반 로컬 검색과 관심종목 통합
- OHLC 캔들 차트와 MA5·20·60·120, 틱부터 년 단위까지 봉 전환
- Vim 스타일 이동, 콜론 명령과 좁은 터미널을 고려한 자산 열 탐색
- 변화율·거래량·고점 거리·체결강도에 근거한 설명 가능한 규칙 분석

## 아키텍처와 성능 전략

Bubble Tea의 단방향 상태 흐름 위에서 애플리케이션 서비스는 증권사 응답 필드가 아닌 포트 인터페이스에만 의존합니다. 공급자별 변경을 어댑터 내부로 격리해 다른 증권사를 같은 방식으로 추가할 수 있게 했습니다.

첫 화면은 `SQLite 스냅샷 → 최신 계좌·환율 → 종목별 시세·분석` 순서로 표시합니다. 외부 API가 느리거나 일시적으로 실패해도 마지막 정상 화면을 즉시 보여주고, 원격 데이터가 도착하는 대로 교체합니다.

## 조회 전용 안전 경계

- 실행 경로에서 주문 기능과 주문 포트를 제외했습니다.
- 키움 API는 허용된 조회 API ID와 경로 조합만 요청합니다.
- App Key, Secret과 토큰은 SQLite나 설정 파일이 아닌 OS 키링에 저장합니다.
- 진단 출력에서 토큰·계좌번호·비밀값을 제외합니다.
- NH 토큰은 만료 시각과 함께 캐시해 불필요한 재발급을 줄였습니다.

## 검증과 범위

Go test, `httptest`, `go vet`으로 도메인 계산, API 계약, 저장소와 TUI 회귀를 검증합니다. 금액과 수익률은 `decimal`로 계산해 부동소수점 오차를 피했습니다. 이 프로젝트는 개인 투자 현황을 조회하는 도구이며 주문 실행이나 투자 수익을 보장하는 기능은 포함하지 않습니다.
