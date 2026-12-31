# AI Market Briefing

> 복잡한 국내 증시 정보를 AI가 요약하고, 관심 종목의 주요 이슈와 시장 분위기를 한눈에 보여주는 웹 애플리케이션입니다.

## 프로젝트 소개

AI Market Briefing은 여러 경제 뉴스와 시장 정보를 일일이 찾아보는 대신, Google 검색과 Gemini를 활용하여 국내 주식 시장의 주요 흐름을 한국어로 정리합니다. KOSPI·KOSDAQ 지수부터 섹터별 동향, 주목 종목의 분석까지 하나의 화면에서 확인할 수 있도록 구성했습니다.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 시장 브리핑 | KOSPI·KOSDAQ 지수 및 등락 정보, 주요 시장 흐름 요약 |
| 주목 종목 | AI가 선정한 주요 종목 목록 제공 |
| 종목별 AI 분석 | 선택한 종목의 최신 이슈와 실적 관련 정보, 동향 및 위험 요소 요약 |
| 시장 심리 시각화 | AI가 산출한 0~100점의 긍정도를 게이지로 표시 |
| 모의 API | Gemini 호출 없이 고정된 샘플 데이터로 API 응답 확인 |
| 사용자 인터페이스 | 모바일 화면을 고려한 다크 테마, 로딩·오류 표시 및 브리핑 재시도 |

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Language | JavaScript |
| Framework | Next.js 16 (App Router), React 19 |
| Styling | Tailwind CSS 4 |
| Backend | Next.js Route Handlers |
| AI | AI SDK 6, `@ai-sdk/google` 3, Gemini 2.5 Flash-Lite |
| Search | Gemini Google Search Tool |

## 서비스 구조

```mermaid
flowchart TD
    A[사용자] --> B[Next.js / React UI]
    B -->|시장 브리핑 또는 종목 분석 요청| C[GET /api/report]
    C --> D[AI SDK]
    D --> E[Gemini 2.5 Flash-Lite]
    E <-->|검색 및 정보 수집| F[Google Search]
    E -->|생성된 텍스트| D
    D -->|JSON 추출 및 파싱| C
    C -->|JSON 응답| B
    B --> A
```

1. 메인 화면에 접근하면 `/api/report`로 시장 브리핑을 요청합니다.
2. 서버의 Route Handler가 AI SDK를 통해 Gemini 모델을 호출하고 Google Search 도구를 제공합니다.
3. 모델에 지정된 JSON 형식으로 응답하도록 요청하고, 생성된 텍스트에서 JSON 객체를 추출해 파싱합니다.
4. 프론트엔드는 시장 지수, 헤드라인, 주목 종목을 표시합니다. 종목 선택 시 `stock` 쿼리 파라미터를 전달하여 분석 결과를 표시합니다.

## 프로젝트 구조

```text
ai-market-briefing/
├── public/
├── src/
│   └── app/
│       ├── api/
│       │   ├── mock/route.js     # 샘플 데이터 API
│       │   └── report/route.js   # Gemini 기반 브리핑 및 종목 분석 API
│       ├── about/page.js        # 서비스 소개
│       ├── page.js              # 메인 브리핑 화면
│       ├── layout.js            # 공통 레이아웃
│       └── globals.css          # 전역 스타일 및 테마
├── package.json
├── package-lock.json
└── README.md
```

## 시작하기

### 1. 사전 준비

- Node.js 20.9 이상 및 npm
- [Google AI Studio](https://aistudio.google.com/apikey)에서 발급한 Gemini API 키 (실제 브리핑 호출 시 필요)

### 2. 저장소 복제 및 의존성 설치

```bash
git clone https://github.com/jagseeun/ai-market-briefing.git
cd ai-market-briefing
npm ci
```

### 3. 환경 변수 설정

프로젝트 루트에 `.env.local` 파일을 생성합니다.

```dotenv
GOOGLE_GENERATIVE_AI_API_KEY=your_api_key_here
```

API 키는 서버 환경 변수로 관리하며 GitHub에 커밋하지 않습니다.

### 4. 개발 서버 실행

```bash
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)에 접속합니다.

### 5. 프로덕션 빌드 및 실행

```bash
npm run build
npm start
```

## API 명세

| Method | Endpoint | 설명 |
| --- | --- | --- |
| GET | `/api/report` | AI 시장 브리핑 조회 |
| GET | `/api/report?stock=삼성전자` | 해당 종목의 AI 분석 조회 |
| GET | `/api/mock` | 고정된 시장 브리핑 테스트 데이터 조회 |
| GET | `/api/mock?stock=삼성전자` | 고정된 종목 분석 테스트 데이터 조회 |

**시장 브리핑 응답 필드**

| 필드 | 설명 |
| --- | --- |
| `markets` | 시장명(`name`), 지수(`value`), 등락(`change`), 상승 여부(`up`) 목록 |
| `headline` | 시장 주요 흐름 및 배경 요약 |
| `hotStocks` | 주목 종목명 배열 |

**종목 분석 응답 필드 (`/api/report`)**

| 필드 | 설명 |
| --- | --- |
| `sentiment` | AI가 산출한 시장 긍정도 (0~100) |
| `summary` | 현재 상황 및 전망에 대한 요약 |
| `insights` | 주요 분석 항목 배열 (`type`, `text`) |

브리핑 API에서 오류가 발생하면 HTTP 500과 `error` 필드를 반환합니다.

### Mock API 확인

개발 서버 실행 후 다음 명령어로 AI API 키 없이 샘플 응답을 확인할 수 있습니다.

```bash
curl http://localhost:3000/api/mock
curl 'http://localhost:3000/api/mock?stock=Samsung'
```

현재 메인 화면은 `/api/report`를 호출하며 Mock API로 자동 전환하지 않습니다. 또한 Mock 종목 분석의 `insights`에는 실제 API의 `text` 대신 `txt` 필드가 사용됩니다.

## 한계 및 개선 방향

- **데이터 정확성:** 검색 기반 AI 생성 정보를 사용하므로 거래소 공식 데이터나 실시간 시세 피드와 차이가 있을 수 있습니다. 데이터 출처와 조회 시각을 표시하고 교차 검증하는 기능을 개선할 수 있습니다.
- **응답 안정성:** 현재 텍스트에서 JSON을 추출하는 방식으로, 스키마 검증 및 Mock 응답 필드 통일이 필요합니다.
- **운영 효율:** 요청마다 AI를 호출하는 구조로, 캐싱과 호출 제한을 도입하여 응답 시간 및 API 사용량을 관리할 수 있습니다.

## 참고 사항

본 프로젝트는 시장 정보 탐색을 돕기 위한 서비스이며 투자 권유나 수익률 예측을 목적으로 하지 않습니다. AI 긍정도는 실제 수익 확률이 아니며, 제공되는 정보는 공식 시장 데이터 및 원문을 통해 확인해야 합니다.

## 참고 문서

- [Next.js Documentation](https://nextjs.org/docs)
- [AI SDK - Google Provider](https://ai-sdk.dev/providers/ai-sdk-providers/google-generative-ai)
- [Gemini API](https://ai.google.dev/gemini-api/docs)
