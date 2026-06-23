# 나만의 AI 비서 웹앱 — Claude Code 작업 지시서

> GitHub Pages로 무료 배포하는 개인용 AI 비서 대시보드.
> 명언 / 날씨·코디 / 경제뉴스·주식·금시세 / FAQ 챗봇 + 모바일 반응형.
> **API 키·Secret 일절 사용 안 함. 전부 웹스크래핑 + 정적 JSON 방식.**

---

## 0. 가장 중요한 아키텍처 원칙 (먼저 읽어주세요)

GitHub Pages는 **서버가 없는 정적 호스팅**입니다.

1. **동적 데이터(날씨/뉴스/주식/금시세)는 브라우저에서 직접 못 가져옴**
   → 스크래핑은 CORS로 차단되고, 정적 사이트엔 백엔드가 없음.
   → **해결: GitHub Actions가 새벽에 Python으로 스크래핑 → `data/*.json` 저장 → 커밋/배포. 프론트는 JSON만 읽어서 렌더.**

2. **API 키·Secret을 일절 쓰지 않음**
   → 날씨: API 키 대신 **네이버 날씨 웹스크래핑**.
   → 챗봇: 라이브 API 호출 없이 **정적 `faq.json` 클라이언트 검색**.
   → `faq.json`은 **Claude Code가 작업 세션 중에 PDF 2개를 직접 읽어 한 번 생성**(런타임 API 호출 없음 = 키 불필요).

---

## 1. 기술 스택

- **Frontend**: HTML + CSS + Vanilla JS (단일 페이지, 빌드 도구 없음, 모바일 반응형)
- **데이터 수집**: Python 3 (`requests`, `beautifulsoup4`, `yfinance`)
- **자동화/배포**: GitHub Actions (cron) + GitHub Pages
- **API 키 / Secret**: **없음**

---

## 2. 폴더 구조 (정확히 이대로 생성)

```
my-ai-assistant/
├── index.html
├── quotes.json                 # 영어 명언 데이터(정적, 50~100개)
├── assets/
│   ├── css/
│   │   └── style.css           # 모바일 반응형 토큰 포함
│   └── js/
│       ├── quotes.js           # 명언 랜덤 표시
│       ├── weather.js          # weather.json 렌더 + 무신사 코디 링크
│       ├── news.js             # news.json 렌더 (뉴스/주식/금시세)
│       └── chatbot.js          # 플로팅 버튼 + 사이드 패널 + faq.json 검색
├── data/                       # 갱신되는 JSON
│   ├── weather.json            # Actions가 매일 06:00 KST 갱신
│   ├── news.json               # Actions가 매일 06:00 KST 갱신
│   └── faq.json                # 정적(가이드 바뀔 때만 재생성)
├── scripts/                    # Actions가 실행하는 Python (키 불필요)
│   ├── fetch_weather.py        # 네이버 날씨 스크래핑
│   └── fetch_news.py           # 네이버 뉴스 스크래핑 + yfinance + 금시세
├── docs/                       # 원본 가이드 PDF 2개를 여기로 이동
│   ├── chatgpt_guide.pdf
│   └── claude_code_guide.pdf
└── .github/workflows/
    ├── update-data.yml         # 매일 06:00 KST 데이터 갱신
    └── deploy.yml              # GitHub Pages 배포
```

> 참고: `faq.json`은 자동 갱신 대상이 아니므로 `scripts/`에 생성 스크립트를 두지 않습니다.
> 대신 **Claude Code가 `docs/`의 PDF를 직접 파싱해 `data/faq.json`을 생성**합니다.

---

## 3. 기능 상세

### ① 영어 명언 (페이지 최상단)
- 구조: 영어 명언(크게) → 아래 한글 해석 → 작자.
- **새로고침할 때마다 랜덤**으로 바뀌도록 클라이언트 JS만 사용.
- `quotes.json` 형식: `[{ "en": "...", "ko": "...", "author": "..." }, ...]`
- 명언 50~100개를 직접 생성해서 채워주세요(유명 인용구, 검증 가능한 작자 위주).

### ② 오늘의 날씨 + 날씨별 코디 (매일 06:00 KST 갱신, 키 불필요)
- **날씨 소스: 네이버 날씨 웹스크래핑** (`requests` + `BeautifulSoup`).
  - 예: `https://search.naver.com/search.naver?query=서울날씨` 결과의 날씨 영역 파싱.
  - 현재 기온 / 날씨 상태 / 최고·최저 기온 추출 → `data/weather.json` 저장.
  - ⚠️ 네이버 페이지 구조 변경 시 셀렉터가 깨질 수 있으니 파싱 실패 시 예외 처리 + 직전 JSON 유지.
- **기온 구간별 코디 매핑 → 무신사 검색 URL** (무신사 공개 API 없음):
  | 기온 | 코디 키워드 | 링크 예시 |
  |---|---|---|
  | 28℃↑ | 반팔/린넨 | `https://www.musinsa.com/search/musinsa/integration?q=린넨셔츠` |
  | 17~27℃ | 셔츠/가디건 | `...?q=가디건` |
  | 9~16℃ | 자켓/니트 | `...?q=자켓` |
  | 8℃↓ | 코트/패딩 | `...?q=패딩` |
- (선택) Pinterest 검색 링크 보조 추가 가능.
- 링크는 모두 `target="_blank" rel="noopener"`.

### ③ 경제 뉴스 + 주식 + 금시세 (매일 06:00 KST 갱신, 키 불필요)
- `fetch_news.py` (GitHub Actions에서만 실행 — 클라이언트 불가):
  - **네이버 경제 뉴스 스크래핑**: 헤드라인 + 원문 링크 수집.
    - ⚠️ 네이버 robots.txt / 이용약관 유의. 개인용·소량·정중한 요청 간격.
  - **주식**: `yfinance`로 코스피(`^KS11`), 코스닥(`^KQ11`), 나스닥(`^IXIC`), 환율(`USDKRW=X`).
  - **금시세**: 네이버 금융 국제금시세 영역 스크래핑.
  - 결과를 `data/news.json` 저장.
- 프론트(`news.js`): 뉴스 제목 클릭 시 **새 창**(`target="_blank"`)으로 원문. 주식·금시세는 카드로 표시.

### ④ FAQ 챗봇 (플로팅 버튼 → 사이드 패널, 정적·키 불필요)
- **생성(일회성, Claude Code가 수행)**:
  1. `docs/`의 PDF 2개를 파싱(`pypdf` 등으로 텍스트 추출).
  2. **Claude Code가 그 내용을 바탕으로 Q&A 쌍을 작성** → `data/faq.json` 저장.
     - 형식: `[{ "q": "질문", "a": "답변", "tags": ["키워드", ...] }, ...]`
     - ChatGPT 가이드 / 클로드코드 가이드 각각에서 핵심 사용법·자주 묻는 항목을 뽑아 충분히 많이 생성.
  3. (가이드 내용이 바뀌면 이 단계만 다시 실행 — 평소엔 정적.)
- **런타임(클라이언트, 키 없음)**: `chatbot.js`가 `faq.json`을 불러와 **키워드/유사도 검색**으로 가장 가까운 답변 반환.
  - 입력어를 토큰화 → `q`·`tags` 매칭 점수 → 상위 답변 표시. (간단 BM25/포함도 점수로 충분)
  - 매칭 결과가 약하면 "관련 항목" 후보 몇 개를 버튼으로 제시.
- **UI**: 우하단 **플로팅 버튼** → 클릭 시 사이드 채팅 패널 슬라이드 인. 질문 입력 → 답변 표시.

### ⑤ 모바일 반응형
- 데스크톱: 카드 그리드 / 모바일: 단일 컬럼 스택.
- 챗봇 패널: 모바일에서 전체 화면 폭, 터치 타깃 충분히 크게.
- 뷰포트 메타 태그, `rem`/`clamp()` 기반 타이포 토큰 사용.

---

## 4. GitHub Actions (Secret 없음)

### `.github/workflows/update-data.yml`
- 트리거: `schedule` cron `0 21 * * *` (**06:00 KST = 21:00 UTC 전날 — UTC 주의!**) + 수동 `workflow_dispatch`.
- 단계: Python 설치 → `pip install requests beautifulsoup4 yfinance` → `fetch_weather.py`, `fetch_news.py` 실행 → `data/weather.json`·`data/news.json` 변경분 커밋·푸시.
- **Secrets 사용 안 함.** (`faq.json`은 갱신 대상 아님)
- 커밋 권한: 워크플로에 `permissions: contents: write` 부여.

### `.github/workflows/deploy.yml`
- 트리거: `main` 브랜치 푸시 시 → GitHub Pages 배포(`actions/deploy-pages`).
- `update-data`가 데이터를 커밋·푸시하면 이 워크플로가 이어서 배포되도록 연결.

---

## 5. Secrets
- **없음.** 모든 데이터는 무인증 웹스크래핑 / yfinance / 정적 JSON.

---

## 6. 단계별 작업 순서 (이 순서대로 진행)
1. 폴더 구조 + `index.html` 골격 + `style.css`(모바일 반응형 토큰) 생성.
2. `quotes.json`(50~100개) + `quotes.js` — 새로고침 랜덤 동작 확인.
3. `fetch_weather.py`(네이버 날씨 스크래핑) + `weather.js` + 무신사 기온별 매핑.
4. `fetch_news.py`(네이버 뉴스 스크래핑 + yfinance + 금시세) + `news.js`(새 창 링크).
5. `docs/`의 PDF 2개 파싱 → `data/faq.json` 생성 + `chatbot.js`(플로팅 버튼 + 사이드 패널 검색).
6. `.github/workflows/` 2개 작성 (`permissions: contents: write`, Secret 없음).
7. 로컬에서 `data/*.json`으로 화면 확인 → 푸시 → 저장소 Settings에서 Pages 활성화 → Actions 수동 실행으로 데이터 채우기.

---

## 7. 검증 체크리스트 (배포 후 확인)
- [ ] 새로고침마다 명언이 랜덤으로 바뀌는가
- [ ] 네이버 날씨 스크래핑이 매일 06:00 KST(=cron 21:00 UTC)에 도는가
- [ ] 기온대별 무신사 링크가 새 창으로 열리는가
- [ ] 뉴스/주식/금시세가 채워지고 뉴스 링크가 새 창으로 열리는가
- [ ] 챗봇 플로팅 버튼 → 사이드 패널 → 질문 시 faq.json에서 답이 나오는가
- [ ] 모바일에서 단일 컬럼 + 챗봇 전체 폭으로 잘 보이는가
- [ ] 저장소 어디에도 API 키/Secret이 없는가
