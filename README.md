# 대한민국 증시 n8n 트레이딩 툴 만들기

한국 증시에 n8n을 이용해서 트레이딩 툴을 만들 때 밟아야 할 스텝과 사용할 API를 표로 정리한 가이드입니다.

## 전체 로드맵

시작 → API 선정 → 계좌/API 신청 → n8n 구성 → 인증 → 시세/계좌 → 트레이딩 → 리스크 → 완료

---

## 1. 사용할 API 선정

### 거래용 API (매수/매도 실행)

한국투자증권 Open API (REST, 추천) / 키움증권 Open API (COM 기반) / NH투자증권 API (REST)

| 증권사 | API 유형 | 비고 |
|--------|----------|------|
| **한국투자증권 Open API** | REST | 문서화 잘 됨, 개인 투자자 무료, 추천 |
| 키움증권 Open API | COM 기반 | n8n 연동 시 별도 브릿지 필요 |
| NH투자증권 API | REST | REST 지원 |

### 시세/차트/재무 데이터 API

한국투자증권 Open API (실시간·일봉 시세, 체결 내역) / 한국거래소 KRX (공시) / 네이버·카카오 (스크래핑)

| API | 용도 | 비고 |
|-----|------|------|
| **한국투자증권 Open API** | 실시간·일봉 시세, 체결 내역 | REST 연동 가능 |
| 한국거래소(KRX) | 공시 등 | 공식 데이터 |
| 네이버 금융 / 카카오 | 스크래핑 | 정책 변동 리스크 있음 |

---

## 2. 구체적인 스텝

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '15px', 'fontFamily': 'arial', 'primaryBorderWidth': '4px', 'lineColor': '#333', 'arrowheadColor': '#333' }}}%%
flowchart TB
    S1["① 계좌 / API 신청<br/>─────────────────<br/>계좌 개설 → API 신청 → 키 발급 → 환경 확인"]
    S2["② n8n 환경 구성<br/>─────────────────<br/>설치 → 노드 준비 → API 연동"]
    S3["③ 인증 구현<br/>─────────────────<br/>토큰 발급 → 헤더 설정 → 갱신 워크플로우"]
    S4["④ 시세 / 계좌 워크플로우<br/>─────────────────<br/>주가 조회 → 계좌 조회 → 주문 실행"]
    S5["⑤ 트레이딩 로직<br/>─────────────────<br/>조건 체크 → 스케줄 → 알림"]
    S6["⑥ 리스크 관리<br/>─────────────────<br/>주문 제한 → 손익 기준 → 에러 대응"]
    S1 ==> S2 ==> S3 ==> S4 ==> S5 ==> S6
```

| Step | 구분 | 할 일 | 상세 |
|------|------|-------|------|
| 1 | 증권사 계좌 및 API 신청 | 계좌 개설 | 한국투자증권(또는 다른 증권사) 계좌 개설 |
| 1 | | API 신청 | 해당 증권사 홈페이지에서 Open API 사용 신청 |
| 1 | | 키 발급 | App Key, App Secret 발급 |
| 1 | | 환경 확인 | 모의투자/실전 구분 확인 |
| 2 | n8n 환경 구성 | n8n 설치 | Docker 또는 npm |
| 2 | | 노드 준비 | HTTP Request, Webhook 노드 위주로 사용 |
| 2 | | API 연동 | 한국투자증권 REST API는 HTTP Request로 호출 |
| 3 | 인증 구현 | 토큰 발급 | 한국투자증권 OAuth 토큰 발급 API 호출 |
| 3 | | 토큰 설정 | Access Token → 헤더에 `Authorization: Bearer {token}` |
| 3 | | 갱신 워크플로우 | 토큰 만료 시 재발급 (스케줄 + HTTP Request) |
| 4 | 시세/계좌 워크플로우 | 주가 조회 | 일봉/분봉 시세 API 호출 |
| 4 | | 계좌 조회 | 계좌 정보 API 호출 |
| 4 | | 주문 실행 | 매수/매도 주문 API 호출 (테스트는 모의투자로) |
| 5 | 트레이딩 로직 | 조건 체크 | IF/Switch 노드로 매수·매도 조건 분기 |
| 5 | | 스케줄 | Cron으로 특정 시간마다 실행 |
| 5 | | 알림 | 슬랙, 이메일, 텔레그램 등으로 결과 전송 |
| 6 | 리스크 관리 | 주문 제한 | 주문 금액/수량 제한 |
| 6 | | 손익 기준 | 손절/익절 기준 설정 |
| 6 | | 에러 대응 | 에러 발생 시 알림 및 로그 저장 |

---

## 3. 한국투자증권 API 엔드포인트 예시

토큰 발급 (POST) → 일봉 시세 (GET) → 현재가 (GET) → 계좌 잔고 (GET) → 주문 매수/매도 (POST)

| 용도 | 메서드 | 엔드포인트 |
|------|--------|------------|
| 토큰 발급 | POST | `https://openapivts.koreainvestment.com:29443/oauth2/tokenP` |
| 일봉 시세 | GET | `https://openapivts.koreainvestment.com:29443/uapi/domestic-stock/v1/quotations/inquire-daily-price` |
| 현재가 | GET | `https://openapivts.koreainvestment.com:29443/uapi/domestic-stock/v1/quotations/inquire-price` |
| 주문 (매수) | POST | `https://openapivts.koreainvestment.com:29443/uapi/domestic-stock/v1/trading/order-cash` |
| 계좌 잔고 | GET | `https://openapivts.koreainvestment.com:29443/uapi/domestic-stock/v1/trading/inquire-balance` |

※ 실제 URL·파라미터는 한국투자증권 개발자 센터 최신 문서 기준으로 확인 필요

---

## 4. n8n 워크플로우 구조 예시

Cron 트리거 → 토큰 발급/갱신 → 시세 조회 → 조건 분기 (매수 조건 / 매도 조건 / 대기) → 주문 API 호출 → 알림 전송

| 순서 | 노드 | 설명 |
|------|------|------|
| 1 | Cron 트리거 | 실행 시점 설정 |
| 2 | 토큰 발급/갱신 | OAuth 토큰 획득 |
| 3 | 시세 조회 | 주가 데이터 수집 |
| 4 | 조건 분기 | 매수/매도 조건 판단 |
| 5 | 주문 API 호출 | 매수 또는 매도 실행 |
| 6 | 알림 | 결과 전송 (슬랙, 텔레그램 등) |

---

## 5. 참고사항

모의투자 (충분히 테스트 후 실전) / API 호출 제한 (초당·일별 요청 수 확인) / 웹소켓 (실시간 시세 시 별도 연동)

| 항목 | 내용 |
|------|------|
| **모의투자** | 충분히 테스트 후 실전 사용 |
| **API 호출 제한** | 초당/일별 요청 수 확인 필요 |
| **웹소켓** | 실시간 시세 필요 시 n8n Webhook 또는 별도 서버와 연동 검토 |
