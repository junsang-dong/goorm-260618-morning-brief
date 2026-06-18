# 🌅 Daily Brief — AI 일간 브리핑 어시스턴트

> 구름(Goorm) AI 어시스턴트 교육과정 Day 14 실습 산출물  
> 작성: 동준상 · 넥스트플랫폼

---

## 프로젝트 개요

오늘의 **날씨 · 환율 · 뉴스 헤드라인**을 자동으로 수집해 Claude가 하루 브리핑을 생성해주는 AI 웹 어시스턴트입니다.

### 핵심 학습 개념

```
외부 데이터 수집 (API) → 프롬프트 삽입 (Context Injection) → LLM 결과 출력
```

이 3단계 파이프라인은 **RAG(Retrieval-Augmented Generation)의 가장 단순한 형태**입니다.

---

## 실행 방법

빌드 도구나 서버 불필요 — `index.html` 파일을 브라우저에서 바로 열면 됩니다.

```bash
open index.html   # macOS
```

또는 로컬 서버로 실행:

```bash
npx serve .
```

### 최초 실행 시

1. 브라우저에서 `index.html` 열기
2. API Key 입력 모달에서 키 입력
   - **Claude API Key** (필수) — [Anthropic Console](https://console.anthropic.com) 발급
   - **ExchangeRate API Key** (선택) — [exchangerate-api.com](https://www.exchangerate-api.com) 무료 계정 발급
3. 날씨·환율·뉴스 카드 로드 확인
4. **브리핑 생성** 버튼 클릭 → Claude 실시간 스트리밍 출력

---

## 기술 스택

| 구분 | 내용 |
|------|------|
| 파일 구조 | 단일 HTML 파일 (`index.html`) |
| 언어 | HTML5 · CSS3 · Vanilla JavaScript (ES2022) |
| 비동기 처리 | `fetch()` · `async/await` · `Promise.all` |
| 스트리밍 | `ReadableStream` + SSE 파싱 |

---

## 연동 API

| API | 용도 | 인증 |
|-----|------|------|
| [Open-Meteo](https://open-meteo.com) | 현재 날씨 (기온·상태·강수 확률) | 불필요 |
| [ExchangeRate-API](https://www.exchangerate-api.com) | USD/KRW · JPY/KRW 환율 | API Key |
| [RSS2JSON](https://rss2json.com) | BBC 코리아 뉴스 헤드라인 5건 | 불필요 |
| [Claude API](https://docs.anthropic.com) | 브리핑 텍스트 생성 (스트리밍) | API Key |

---

## 시스템 아키텍처

```
[브라우저]
    │
    ├─── ① Geolocation API → 위도·경도 획득
    │
    ├─── ② Promise.all 병렬 호출
    │         ├─→ Open-Meteo   → 날씨 데이터
    │         ├─→ ExchangeRate → 환율 데이터
    │         └─→ RSS2JSON     → 뉴스 헤드라인
    │
    ├─── ③ Context Builder → 프롬프트 문자열 조립
    │
    ├─── ④ Claude API (claude-sonnet-4-6) → 브리핑 스트리밍
    │
    └─── ⑤ DOM 렌더링 → 타이핑 효과 출력
```

---

## 주요 구현 내용

### 데이터 수집
- `Geolocation API`로 현재 위치 자동 감지 (실패 시 서울 기본값)
- OpenStreetMap 역지오코딩으로 도시명 표시
- WMO 날씨 코드 전체 한글·이모지 매핑 테이블

### UI/UX
- **5단계 상태 관리**: 스켈레톤 로더 → 데이터 표시 → 브리핑 생성 중 → 완료 → 오류
- CSS Custom Properties 기반 디자인 토큰 시스템
- 8pt 그리드 · 3열 → 2열 → 1열 반응형 레이아웃
- 브리핑 타이핑 커서 효과 (SSE 스트리밍 연동)
- 클립보드 복사 + 토스트 알림

### 보안
- API Key는 `sessionStorage`에만 저장 (탭 닫으면 자동 삭제)
- Claude 브라우저 직접 호출 시 `anthropic-dangerous-direct-browser-access: true` 헤더 사용 (학습용)

---

## 파일 구조

```
index.html
├── <style>
│     ├── CSS Variables (디자인 토큰)
│     ├── 레이아웃 (Header, DataGrid, BriefingSection, ActionBar)
│     ├── 컴포넌트 (Card, Button, Modal, Skeleton, Toast)
│     └── 애니메이션 (fadeIn, shimmer, blink, spin)
│
└── <script>
      ├── CONFIG          — API 엔드포인트, 모델명
      ├── WMO_CODES       — 날씨 코드 → 한글·이모지 매핑
      ├── fetchWeather()  — Open-Meteo 호출
      ├── fetchRates()    — ExchangeRate-API 호출
      ├── fetchNews()     — RSS2JSON 호출
      ├── buildPrompt()   — 컨텍스트 → 프롬프트 조립
      ├── streamBriefing()— Claude API 스트리밍
      ├── render*()       — DOM 업데이트 함수군
      ├── saveKeys()      — sessionStorage 저장
      └── init()          — 앱 초기화
```

---

## 보안 주의사항

> **학습용 프로젝트입니다.**

- API Key를 GitHub 등 공개 저장소에 절대 업로드하지 마세요.
- 실제 서비스 배포 시에는 백엔드 서버에서 키를 관리해야 합니다.
- Claude API 브라우저 직접 호출은 프로토타입 목적에만 사용하세요.

---

*Goorm AI 어시스턴트 교육과정 Day 14 · 동준상 · 넥스트플랫폼*
