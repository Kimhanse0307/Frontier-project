# 자산배분 & 효율적 프론티어 챗봇

종목을 고르면 네 가지 모델로 투자 비중을 계산하고, 결과를 차트와 AI 설명으로 보여 주는 웹 서비스입니다.

4인 팀 · 백엔드·모델링(기여도 25%) · 2025.11 ~ 2025.12

![첫 화면](images/main.png)

## 문제

초보 투자자는 "어떤 종목을 살까"는 고민해도 "얼마씩 나눌까"는 정하기 어렵습니다. 비중 계산 방법마다 결과가 왜 다른지도 알기 어렵습니다. 그래서 같은 종목으로 여러 모델을 비교하고, 결과를 쉬운 말로 설명하게 했습니다.

## 구조

```mermaid
flowchart LR
    U[사용자] --> F[Next.js<br/>frontend]
    F --> B[Flask API<br/>backend]
    B --> P[pykrx · 네이버 금융<br/>주가와 뉴스]
    B --> M[PyPortfolioOpt<br/>비중 계산]
    B --> G[Gemini<br/>결과 설명]
```

| 단계 | 내용 |
|---|---|
| 자료 수집 | 종목 검색, 가격 이력, 관련 뉴스 |
| 모델 추천 | 최소분산, 최대 샤프, 리스크 패리티, 최대 분산효과 |
| 효율적 프론티어 | 위험 대비 기대수익 곡선과 목표 위험에 맞는 비중 |
| AI 분석 | 계산 결과를 바탕으로 질문과 답변 |

## API

| 메서드 | 경로 | 내용 |
|---|---|---|
| GET | `/api/health` | 서버 상태 |
| GET | `/api/stock` | 종목 조회 |
| GET | `/api/price-history` | 가격 이력 |
| GET | `/api/search-news` | 뉴스 검색 |
| POST | `/api/returns` | 수익률 계산 |
| POST | `/api/optimize/min-variance` | 최소분산 |
| POST | `/api/optimize/max-sharpe` | 최대 샤프 |
| POST | `/api/optimize/risk-parity` | 리스크 패리티 |
| POST | `/api/optimize/max-diversification` | 최대 분산효과 |
| POST | `/api/optimize/target-risk` | 목표 위험 |
| POST | `/api/frontier` | 효율적 프론티어 |
| POST | `/chat` | AI 설명 |

## 실행 방법

백엔드 (http://localhost:5001) · Python 3.11 또는 3.12 (3.13은 고정한 numpy 버전과 맞지 않음)

```bash
cd backend
pip install -r requirements.txt
python run.py
```

프론트엔드 (http://localhost:3000)

```bash
cd frontend
npm install
npm run dev
```

뉴스 검색과 AI 설명을 쓰려면 `backend/.env`에 키를 넣습니다. `.env`는 저장소에 올리지 않습니다.

```
NAVER_CLIENT_ID=
NAVER_CLIENT_SECRET=
GEMINI_API_KEY=
```

## 폴더 구조

```
backend/     Flask API, 자산배분 모델, 데이터 수집
frontend/    Next.js 화면과 차트
```

## 한계

- 개발 모드(`npm run dev`)로 실행해야 합니다. `npm run build`는 `page.tsx`의 타입 오류 때문에 아직 실패합니다.
- 과거 수익률로 계산하므로 미래 수익을 보장하지 않습니다. 학습용 프로젝트이며 투자 권유가 아닙니다.
- 거래 비용과 세금은 계산에 넣지 않았습니다.

**사용 기술**: Python, Flask, PyPortfolioOpt, pykrx, Gemini API, Next.js, React, Chart.js
