# ResearchProjAssist — 프로젝트 현황 메모

> 세션 시작 시 이 파일을 읽고, 완료 작업과 남은 작업을 사용자에게 정리해서 알려줄 것.

---

## ⏸️ 중단 시점 정리 (2026-12-27) — 재개할 때 여기부터 읽을 것

사용자 결정으로 개발을 중단했다. 나중에 같은 기능의 프로그램을 이어서(또는 새로) 만들 때를 위한 기록이다.
아래 내용은 2026-12-27에 배포 데이터, Actions 로그, 사이트 실측으로 확인했다.

### 목표 (1차 범위, 2026-09-29 확정)
바쁜 연구자가 **지원할 수 있는 한국연구재단(NRF) 과제가 언제 공고되는지** 알게 해 주는 것.
1. NRF 공고와 일정 관리  2. 공고문·작성 양식 파일  3. 과거 일정 기반 예정일 산출

### 기능별 상태
| 기능 | 상태 | 설명 |
|---|---|---|
| 자동 실행 (Actions, 하루 4회) | ⏸️ 꺼 둠 | 2026-12-27에 워크플로를 비활성화함. 그전까지는 정상 동작 (2026-08-02 이후 성공 467 / 실패 24 / 취소 3) |
| 일일 메일 (09시 이후 1통, 카드형) | ⏸️ 예약과 함께 멈춤 | 7/18 전환 후 신규로 소개된 공고는 1건뿐. 아래 수집 고장의 영향이 큼 |
| 상태 백업·복원 (JSON → DB) | 🟢 동작 | 캐시가 사라져도 `docs/data/*.json`에서 복원 |
| **NRF 수집** | 🔴 고장 | 매번 읽기는 하지만 DB에는 1건만 저장됨 (원인 A, B) |
| **NTIS 수집** | 🔴 고장 | 2026-08-04 이후 신규 0건 (원인 C) |
| IRIS 수집 | 🟢 동작 | 1차 범위 밖 |
| 양식 파일 링크 수집 | ⚪ 미구현 | 방법은 실측으로 확인 완료 |
| 예정일 산출 | 🟡 임시 | 제목 유사도로 같은 사업을 추정. 사업 번호 기반으로 바꿔야 함 |

### 원인이 확인된 고장 (재개하면 가장 먼저 고칠 것)
- **A. NRF 공고 링크**: 코드는 `onclick`에서 번호를 찾지만 실제로는 `a.title-name`의 `data-post_no`, `data-biz_no`에 있다.
  모든 공고의 URL이 목록 주소로 같아져서 "이미 있는 공고"로 버려진다.
- **B. NRF 조회 기간**: `_build_list_url()`은 전체 기간(`bizSearchRegDttmAllYn=Y`)을 요청하지만, 연도가 비어 있으면
  사이트가 **이번 달**로 바꿔 버린다 (12/27 실측: 운영 URL 19건, 연도 지정 URL 333건).
  지난달에 올라와 아직 접수 중인 공고를 놓치고, 매달 1일 무렵에는 0건이라 "구조 변경 의심" 경보가 잘못 울린다.
  → `collect_nrf_historical.build_year_page_url()`처럼 연도와 시작월·종료월을 지정할 것.
- **C. NTIS 링크**: 사이트가 링크에서 `?roRndUid=...`를 빼서 100건의 URL이 모두 `view.do` 하나로 같아졌다. A와 같은 유형.
- **재발 방지**: 고장 감지가 "몇 줄 읽었는가"만 본다. **서로 다른 URL 수**와 **마지막 신규 등록일**도 확인해야 A와 C를 잡는다.

### NRF 사이트 실측 정보 (새로 만들어도 그대로 쓸 수 있음)
- 목록: `https://www.nrf.re.kr/page/362?menuNo=362&bizNotGubn=guide&searchRegChoiceDttm=M&bizSearchRegDttmAllYn=N&searchRegYearDttm={연도}&searchRegStartMonthDttm=01&searchRegEndMonthDttm=12&pageSize=100&pageNum={쪽}`
  - JS로 그려지므로 Playwright가 필요하다. 공고 1건 = `div.public-notice-block`, 분야는 `[ ]` 안, 기간은 `접수일자 : 시작 ~ 마감`
  - 연간 약 300건 (2021: 301, 2022: 299, 2023: 296, 2024: 306, 2025: 319, 2026: 333)
- 상세: `https://www.nrf.re.kr/biz/notice/view?ac=view&postNo={post_no}&menuNo=362&bizNo={biz_no}`
- 첨부: 상세 페이지에서 `onclick`에 `fnCommonFileDownload`가 있는 링크 → `https://www.nrf.re.kr/download/post/loading/{파일번호}`
  - 로그인 없이 바로 받아진다. 2021년 공고의 첨부 7개도 2026-09에 모두 받아졌다. 공고문·신청요강·양식·매뉴얼·FAQ가 파일명으로 구분된다
- `biz_no`는 사업 고유 번호로 보인다. 2021년 1쪽에서 같은 번호가 여러 공고에 반복됨을 확인했으나, **연도를 넘어 유지되는지는 아직 확인하지 않았다** (예정일 산출의 전제이므로 먼저 확인할 것)

### 재사용할 것
- `docs/data/historical.json`: NRF 2020-12 ~ 2026-06 공고 1,720건의 제목·분야·접수기간·마감일.
  개별 링크와 사업 번호가 없고, 제목이 같은 공고 45건가량이 빠져 있어 **다시 수집하는 편이 낫다** (2분 정도 걸림)
- `scripts/collect_nrf_historical.py`(연도별 수집), `src/notifiers/email.py`의 `send_digest`(카드형 메일),
  `run_daily_digest`(하루 1통 규칙), `.github/workflows/scrape.yml`(예약 실행·충돌 방지)
- 확정된 사용자 요구: 09시 하루 1통, 신규 1회 + D-30/14/7/3/1, 무관 공고 차단 우선, 양식은 링크만 모으고 요청한 건만 내려받기

### 테스트 상태
- `python scripts/test_digest.py` 12/12 통과
- `python -m pytest tests` 24/25 통과. 실패 1건(`test_keyword_match_in_description`)은 Phase 18에서 일부러 없앤
  본문 매칭을 아직 기대하는 옛 테스트이므로, 재개할 때 테스트를 고치면 된다

### 재개 절차
1. `git pull --rebase origin main` (중단 시점 기준 로컬이 490커밋 뒤처짐, 원격 변경은 `docs/data/`뿐)
2. A·B 수정 → 서로 다른 URL 수가 공고 수와 같은지 확인 → 5년치 재수집
3. `gh workflow enable scrape.yml --repo LeeSCacp/ResearchSearch`로 예약 실행 켜기
4. 아래 "남은 작업" 표의 2번부터 진행

참고: NTIS·IRIS를 끄는 변경(Phase 20)은 2026-09-29에 만들어 2026-12-27에 커밋했다. 예약을 끈 뒤에 올렸으므로 서버에서 실행된 적은 없다. 예약을 다시 켜면 NRF만 수집한다.

---

## 프로젝트 경로 이력

| 구분 | 경로 |
|------|------|
| 변경 전 | `D:\ResearchProjAssist` |
| 현재 | `D:\ClaudeCodeProj\ResearchProjAssist` |
| 변경일 | 2026-05-30 |

---

## 프로젝트 개요

한국연구재단(NRF), NTIS, IRIS에서 연구과제 공고를 자동 수집하고,
키워드/분야 필터링 후 이메일(텔레그램 예정)로 알림을 보내는 자동화 시스템.

- **스택**: Python 3.14 + FastAPI + SQLite + APScheduler + Playwright + httpx
- **대시보드**: http://localhost:8000
- **실행**: `python src/main.py` (또는 .claude/launch.json 참조)

---

## 완료된 작업

### Phase 1 — 기반 구축
- [x] 전체 아키텍처 설계 및 프로젝트 구조 생성
- [x] SQLAlchemy 모델 (`Announcement`, `Filter`)
- [x] BaseScraper 추상 클래스 + AnnouncementData DTO
- [x] NRF 스크래퍼 (Playwright SPA 방식)
- [x] NTIS 스크래퍼 (httpx + BeautifulSoup, `table.basic_list` 타겟)
- [x] IRIS 스크래퍼 (Playwright, onclick 패턴 파싱)
- [x] FilterEngine 기본 구현
- [x] EmailNotifier (SMTP)
- [x] TelegramNotifier (비활성화 상태)
- [x] APScheduler 기반 스케줄러 (6시간 간격)
- [x] FastAPI 웹 대시보드

### Phase 2 — 버그 수정 및 안정화
- [x] TemplateResponse API 수정 (Starlette 최신 버전 호환)
- [x] Windows --reload 모드 OSError 수정 (launch.json에서 제거)
- [x] NTIS td 인덱스 정확 매핑 (td[3]=제목, td[4]=부처, td[5]=접수일, td[6]=마감일)
- [x] NRF URL 수정 + Playwright 전환
- [x] IRIS URL 수정 (`retrieveBsnsAncmBtinSituListView.do`) + onclick 파싱
- [x] asyncio.get_event_loop() → asyncio.run() (Python 3.14)
- [x] config.py DB 경로 절대경로 변환
- [x] 초기 스크래핑 safe wrapper (서버 기동 보호)
- [x] 테스트 25개 전부 통과

### Phase 3 — 이메일 알림 연결 (우선순위 1번 완료)
- [x] Gmail SMTP 연결 (smtp.gmail.com:587)
- [x] 발신/수신 이메일: tirano1019@gmail.com
- [x] Gmail 앱 비밀번호 설정 (.env 파일)
- [x] test_connection() / send_test() 메서드 추가
- [x] 이메일 HTML 템플릿 개선 (D-day 색상 표시)
- [x] scripts/test_email.py 테스트 스크립트
- [x] 실제 테스트 메일 수신 확인 완료

### Phase 4 — 복합 필터 엔진 (우선순위 3번 완료)
- [x] `src/filters/synonyms.yaml` — 동의어 사전 (13그룹, 130여 단어)
- [x] `src/filters/engine.py` 전면 재작성
  - 동의어 확장 검색 (예: "AI" → 인공지능, 머신러닝, ICT 등)
  - 관련도 스코어링 (매칭 키워드 수로 점수 계산)
  - 정렬: score DESC → 직접매칭 우선 → 마감일 ASC
- [x] `src/web/app.py` — Python 레벨 검색 + /api/synonyms 엔드포인트
- [x] `src/web/templates/index.html` — 관련도 배지 + 동의어 힌트 UI
- [x] 스케줄러(scheduler.py)도 동의어 확장 필터링 적용

---

### Phase 5 — D-day 리마인더 (완료)
- [x] `NotificationLog` 테이블 추가 (채널·이벤트별 발송 이력 관리)
- [x] `src/notifiers/email.py` — `send_reminder()` 추가 + 긴급도별 HTML 템플릿
- [x] `src/scheduler.py` — `run_reminder_cycle()` 추가 (D-7/D-3/D-1 중복 방지)
- [x] `src/main.py` — 매일 09:00 리마인더 스케줄 등록 + reload=True 제거
- [x] `src/web/app.py` + `index.html` — 대시보드에 알림 이력 배지 표시
- [x] `scripts/test_reminder.py` — 수동 테스트 스크립트

### Phase 6 — 공고 상세 정보 자동 수집 (완료)
- [x] `AnnouncementData` DTO에 budget, attachments 필드 추가
- [x] DB `Announcement` 모델에 budget, attachments, detail_fetched 컬럼 추가 (ALTER TABLE 마이그레이션)
- [x] **NTIS** `scrape_detail()`: div.se-contents(본문), div.notice_view 파이프 파싱(예산), div.summary_file(첨부) — 10/10 수집 성공
- [x] **IRIS** `scrape_detail()`: bsnsAncmBtinSituListForm 직접 조작(ancmId POST) → retrieveBsnsAncmView.do 이동, li.write[접수기간](마감일), div.se-contents(본문), 본문 텍스트 붙임 패턴(첨부) — 10/10 수집 성공
- [x] **NRF** `scrape_detail()`: Playwright 상세 URL 직접 방문, th/td 키워드 파싱 — 현재 공모 없어 테스트 대기
- [x] `scheduler.py` `_enrich_new_items()` 추가 — 신규 공고 저장 직후 상세 자동 수집
- [x] `scripts/test_detail.py` — 수동 테스트 스크립트

### Phase 7 — GitHub Pages + Actions 구조 전환 (완료)
- [x] GitHub Actions 워크플로 (`scrape.yml`): 6시간 주기 자동 스크래핑 + JSON 내보내기 + main 브랜치 커밋
- [x] `scripts/run_scrape.py` 진입점 생성 (스크래핑 → 리마인더 → export 순서)
- [x] `src/export.py`: DB → `docs/data/announcements.json` + `docs/data/synonyms.json` 내보내기
- [x] `docs/index.html`: GitHub Pages 정적 대시보드 (JSON 직접 소비)
- [x] DB 캐시 (actions/cache): 실행 간 상태 유지로 중복 알림 방지

### Phase 8 — 텔레그램 활성화 + 이메일 버그 수정 (완료)
- [x] 텔레그램 알림 `enabled: true` 전환 (GitHub Secret TELEGRAM_BOT_TOKEN/CHAT_ID 필요)
- [x] 이메일 버그 수정 (접수 중 토글 + 발송 실패 처리 개선)

### Phase 9 — Google Calendar 연동 (완료)
- [x] `src/notifiers/calendar.py` — 서비스 계정 인증, 마감일 종일 이벤트 등록
- [x] `scheduler.py` `_add_calendar_events()` — 필터 통과 신규 공고만 캘린더 등록
- [x] 인증 우선순위: 환경변수 GOOGLE_CALENDAR_CREDENTIALS(Actions) → 로컬 JSON 파일
- [x] GitHub Secret: GOOGLE_CALENDAR_CREDENTIALS, GOOGLE_CALENDAR_ID

### Phase 10 — 필터 재설계 (완료)
- [x] 심리학 전공 맞춤 키워드 재구성 (심리, 인지, 발달, 노년, 노화, 치매, 고령, AI, 인공지능)
- [x] 제외 키워드 기능 추가 (우주, 항공, 방산, 반도체, 나노, 소재 등 20개+)
- [x] `config.yaml` `exclude_keywords` 섹션 신설
- [x] FilterEngine.matches()에 제외 키워드 우선 평가 로직 추가

### Phase 11 — 대시보드 전면 재설계 (완료)
- [x] 탭 레이아웃 (전체 공고 / 내 분야만 / 전체 요약)
- [x] 중복 공고 병합 (동일 제목 NTIS+IRIS 동시 게재 처리)
- [x] 전체 요약 탭: is_excluded 기반 소프트 필터 — 명백히 무관 분야 공고 숨김
- [x] UX 개선: 접수 중 토글, D-day 색상 배지, 관련도 표시

### Phase 12 — 알림 필터 정확도 개선 (완료, 2026-06-06)
- [x] `matches()` 동의어 확장 제거 — `search()`만 동의어 확장 유지
- [x] `config.yaml`: AI 제거(인공지능 유지), 정신건강 추가, 자율주행 exclude 추가
- [x] 검증 15/15 케이스 정확

### Phase 13 — NRF 과거 5년치 패턴 분석 (진행 중)
- [x] Phase A: 사이트 조사 — URL 파라미터 `searchRegYearDttm=YYYY`로 연도별 조회 가능 확인
- [x] Phase B: 수집 파이프라인 구축
  - DB 모델: `HistoricalAnnouncement`, `CollectionCheckpoint`
  - 스크립트: `scripts/collect_nrf_historical.py`
- [x] Phase C: 전체 수집 완료 — **1,719건** (2020-12 ~ 2026-06, 약 2분 소요)
  - posted_date/deadline 100%, category 95.3% 추출
- [x] Phase D: 분야 라벨링 (광범위 — 제목+카테고리 기반)
  - 인문사회 156건 / 심리학 10건 / 노화 7건 / 심리+AI 0건 / 미분류 1553건
  - `scripts/label_historical.py`
- [x] Phase E: 4가지 패턴 분석 (시즌성·예측·트렌드·마감일)
  - `src/analytics/historical.py` + `scripts/analyze_historical.py`
  - 인사이트: 인문사회 정점 3월(47건), 11월 0건 / 마감 중앙값 7일 / 5년 트렌드 +13건/년
- [x] Phase F: 시각화 대시보드 (`docs/analytics.html`)
  - Chart.js 기반 정적 페이지, 5개 라벨 탭 + 4개 차트
  - 메인 대시보드에서 진입 링크 제공
  - 출력: `docs/data/analytics.json`

### Phase 14 — 라벨링 보강 + 분석 고도화 (완료, 2026-06-07)
- [x] 라벨링 v2: 카테고리 직접 매핑 추가 (SSK, 학술연구교수, 인문사회연구소, 학문후속세대 등)
  - 심리학 10건 → **78건** (8배 증가), 노화 7건, 심리+AI 1건, 인문사회 156건
  - 관심 분야 합집합 188건 = 분석 모집단 (무관 1531건 제외)
- [x] "전체" 라벨 제거 → "관심 분야 통합"(interest)으로 재정의
  - 사용자가 지원하지 않을 공고는 분석 모집단에서 제외
- [x] 분석 모듈 고도화:
  - 시즌성 강도 카이제곱 검정 (강함/보통/약함)
  - 정점월±1 누적 비율
  - 반복 사업 신뢰도 (CV 기반) + 다음 공고 신뢰구간 (±1σ)
  - 연도별 단순 선형 회귀 기울기
  - 마감 기간 IQR + 7일/14일 이내 비율
  - **Top-K 사업** (라벨별 빈도 상위 사업, 신규)
- [x] 대시보드 업데이트:
  - 시즌성 강도 배지, 신뢰도 배지
  - Top 사업 막대그래프 카드 신규
  - 반복 사업 테이블에 신뢰구간 표시
  - 마감 임박(7일 이내 ≥40%) 자동 경고

### Phase 17 — 전체 재검토 후 심각 결함 3건 수정 (완료, 2026-07-03)
> 재검토 계기: "알림 메일 시스템"이라는 본래 목적 기준으로 배포 상태 검증
- [x] **리마인더 필터 누락 수정** — 성공 알림 88건 중 86건이 무관 공고 리마인더(나노소재·항공 등)였음
  - `run_reminder_cycle`에 신규 알림과 동일한 FilterEngine.matches() 적용
  - 사용자가 겪던 "불필요한 메일"의 실제 근원 (Phase 12는 신규 알림 경로만 고쳤음)
- [x] **NRF 운영 스크래퍼 0건 수정** — 한 달간 NRF 공고를 전혀 수집하지 못했음
  - 원인: 구식 `table tbody tr` 파싱 (실제 구조는 `div.public-notice-block`)
  - historical 수집기의 검증된 셀렉터·파싱 로직 이식, 접수 중/예정만 반환
  - 목록에서 category([브래킷])·접수기간 추출 → 필터가 분야 매칭 가능해짐
- [x] **Actions의 analytics.json 0건 덮어쓰기 수정** — 6월 8일 이후 배포 분석이 전부 0건이었음
  - 원인: DB가 gitignore라 NRF 5년치가 Actions에 없는데 Phase 16 로직이 분석을 재실행
  - 해결: `docs/data/historical.json` 내보내기 커밋 + 실행 시 부트스트랩 복원
  - 부수 효과: 점진 누적분의 캐시 유실 위험 제거 (git이 영구 저장소 역할)
  - 검증: 빈 DB에서 1,739건 라벨·날짜 완전 복원 확인
- [x] config.yaml keywords에 인문사회·사회과학·인문학 추가
  - categories는 category 필드에만 매칭되어 제목의 "인문사회연구소지원사업"을 못 잡던 문제
  - 검증: 무관 4건 차단 + 핵심 5건 통과 (9/9)

### Phase 18 — 실사용 불만 개선 A: 필터 정밀화 (완료, 2026-07-18)
> 불만: ① 무관 분야 알림 다수 ② 메일 과다 ③ 가독성 — 이번엔 ①만 (A)
> 진단: 오탐 3건 전부 "인공지능" 단독 키워드가 원인 (2건은 본문 매칭)
- [x] **본문(description) 단독 매칭 제거** — 통과 판정은 제목+분야만
  - `FilterEngine._primary_text()` 신설, matches()가 primary 기준으로 판정
  - "인공지능집적단지 연구"가 본문에 스쳐 통과하던 오탐 차단
- [x] **조건부 키워드(conditional_keywords) 신설** — 인공지능·AI
  - 단독 통과 불가, 핵심 키워드와 동시 등장 시에만 통과 (심리×AI 융합만)
  - "인공지능혁신인재양성" 차단 / "인공지능 기반 심리상담" 통과
- [x] keywords 보강: 노인·인문(인문분야 포괄)·뇌과학·신경과학·상담·정서·정신의학
  - "학습"(기계학습 오탐)·"중견연구"(전 분야 공통) 등은 의도적 제외
- [x] 검증: 회귀 19/19, 배포 111건 오탐 0건, 인문사회 재현율 156/156(100%)
  - 심리학 라벨 재현율 71%: 미통과분은 전 분야 공통 기초연구사업(중견·신진) — 정밀도 우선 의도적 제외

### Phase 18-B+C — 일일 다이제스트 + 카드형 메일 (완료, 2026-07-18)
- [x] **발송 구조 전환**: 매 6시간 즉시 발송 → 매일 09:00 KST 이후 첫 사이클에서 1통 통합
  - `run_daily_digest()` 신설 (scheduler.py) — 신규 + 리마인더 한 통으로
  - `DigestLog` 테이블: KST 날짜당 최대 1통 보장, 내용 없으면 침묵(count=0 기록)
  - 발송 실패 시 미기록 → 같은 날 다음 사이클(15시)이 자동 재시도
  - Actions cron 변경 불필요 (00:00 UTC = 09:00 KST 사이클이 담당)
- [x] **리마인더 확장**: 신규 확인 1회 + D-30/D-14/D-7/D-3/D-1 (기존 d7/d3/d1)
  - REMINDER_THRESHOLDS 오름차순 재정렬 — 가장 긴급한 미발송 단계 하나만 선택
  - 당일 신규로 소개된 공고는 리마인더 중복 제외
- [x] **카드형 메일(C)**: 공고당 카드 — 출처·D-day 색상 배지, 매칭 근거 칩("왜 왔는지"),
  접수기간, 분야, 예산, 공고 보기 버튼. 모바일 1열(600px), 인라인 스타일
  - `FilterEngine.match_reasons()` 신설 — 매칭 근거 추출 (조건부는 "인공지능×심리" 표기)
- [x] 검증: 로직 테스트 10/10 (분류·단계 선택·1일 1통·침묵·멱등) + 미리보기 실발송
- 참고: `run_reminder_cycle`은 레거시로 유지 (test_reminder.py용, 운영 미사용)

### Phase 19 — 동작 안정성 3종: 고장 감지·수집 확대·마감 갱신 (완료, 2026-07-18)
- [x] **O1 침묵 고장 감지** — "고장난 줄 모르는 고장"(NRF 한 달 침묵 사고) 재발 방지
  - BaseScraper.health: 파싱 원시 개수 기준 구조 이상 판정 (접수중 0건은 정상 취급)
  - `SourceHealth` 테이블: 연속 실패 카운터 — 2회(12시간) 이상만 경보 (일시 오류 무시)
  - 다이제스트 발송 실패도 경보 대상
  - `data/health_fail.flag` → scrape.yml 마지막 "수집 상태 점검" 단계가 워크플로 실패 처리
    → GitHub 실패 알림 메일 발송 (데이터 커밋 후 실행이라 수집분은 보존)
- [x] **O2 수집 범위 확대** — 유실 방지
  - NTIS: pageUnit=100 (기존 10건/사이클 → 100건). 검증: 100건 수집
  - IRIS: pageIndex 폼 조작으로 전체 페이지 순회 (기존 1페이지 10건 → 전체). 검증: 25/25건
- [x] **O3 마감일 연장 반영**
  - `_save_new_items`: 기존 URL 공고의 마감일 변경 시 갱신 + 리마인더 발송 기록 삭제
    → 새 마감일 기준 D-30~D-1 단계 재발송. category 빈 값 보완도 함께
  - 검증: 갱신·기록 삭제·신규 미중복 단위 테스트 통과
- [x] 다이제스트 회귀 10/10 재확인

### Phase 17-b — 경미 항목 정리 (완료, 2026-07-07)
- [x] **UTC/KST 시차 수정** — `src/config.py`에 `today_kst()` 추가
  - Actions가 UTC라 D-day가 최대 9시간 이르게 계산되던 문제
  - 적용: scheduler(리마인더), email(D-day 표시), nrf(접수중 판정), analytics(준비 시작일), web
- [x] **sync notice_type 오기록 수정** — 마감일 기준으로 접수중/접수마감 판별
- [x] **캐시 유실 시 중복 알림 방지** — `src/export.py` `restore_announcements()`
  - 커밋된 announcements.json에서 운영 DB 복원 (is_notified=True + 알림 이력까지)
  - run_scrape 시작 시 자동 실행. 검증: 빈 DB에서 93건+이력 108건 복원, 멱등 확인
  - 한계: 제목 중복 병합으로 JSON에서 빠진 공고는 1회 재알림 허용

### Phase 16 — NTIS/IRIS 점진 누적 (완료, 2026-06-07)
- 사이트 조사 결과: NTIS/IRIS는 "실시간 R&D 매칭" 정책으로 5년치 직접 수집 불가
  - NTIS: 6가지 연도 파라미터 시도 모두 무시됨, 마감 공고 보존 안 함
  - IRIS: 5가지 파라미터 시도 모두 무시됨, 현재 진행 중 46건만
- 대안: 운영 DB → historical 자동 동기화로 매일 점진적 누적
- [x] `scripts/sync_to_historical.py` — 운영 DB의 NTIS/IRIS/NRF 공고를 historical로 이관
  - URL 기준 중복 회피, 자동 라벨링 적용
  - 즉시 실행: NTIS 10건 + IRIS 10건 이관 완료 (총 1,739건)
- [x] `scripts/run_scrape.py` 업데이트 — GitHub Actions 매 사이클마다:
  1. 스크래핑 → 2. 리마인더 → 3. JSON export → **4. historical 동기화 → 5. 분석 재실행**
- 결과: 관심 분야 통합 모집단 188 → 190건 (IRIS에서 심리 1 + 노화 1 추가)
- 장기 전망: NTIS 연 ~500건 / IRIS 연 ~200건 누적 예상 → 1년 후 본격 분석 가능

### Phase 15 — 반복 사업 재설계: Preparation Calendar (완료, 2026-06-07)
- [x] 분석 모듈 강화 (`src/analytics/historical.py`):
  - 사업별 평균 마감 기간 추출 (180일 outlier 제거)
  - 권장 준비 시작일 = 다음 공고 예상 − 평균 마감기간 − 30일 버퍼
  - 권장 시작일까지 D-day + 시급도(critical/high/medium/low)
  - 공고일 일관성 (exact/stable/loose/scattered, 월 단위 원형 표준편차)
  - 종료 추정 사업 식별 (2 사이클 이상 미공고)
  - 다음 공고 예측이 과거면 다음 사이클로 자동 보정
- [x] 신규 함수: `action_required()` — 90일 이내 권장 시작 사업 필터
- [x] 신규 함수: `monthly_calendar()` — 월별 정점 사업 매핑
- [x] 대시보드 신규 카드:
  - **🎯 지금 준비해야 할 사업** (최상단, 신호등 색상)
  - **🗓 12개월 정점 캘린더** (월별 그리드 + 일관성 색 막대)
  - 반복 사업 테이블: 평균 마감 / 준비 시작 D-day 컬럼 추가, 종료 추정 사업 회색 처리

---

### Phase 20 — 1차 범위를 NRF로 축소 (2026-09-29)
> 계기: 전체 재검토에서 "범위를 너무 크게 잡았다"는 사용자 판단.
> 1차 목표 = NRF 공고·일정 관리 / 공고문·작성 양식 파일 / 과거 일정 기반 예정일 산출
- [x] NTIS·IRIS 수집 중단 — `config.yaml` `scraping.sites`에서 false (코드·데이터 보존)
  - 다이제스트도 켜진 출처만 대상 (기존 NTIS·IRIS 공고의 리마인더까지 차단)
  - test_digest 12/12 (출처 끔 시나리오 2개 추가)
- [x] 양식 파일 정책 결정: **링크만 수집, 파일은 요청한 건만 내려받기**
  - 근거(실측): 첨부 링크 `https://www.nrf.re.kr/download/post/loading/{파일번호}`는
    로그인·세션 없이 직접 GET 가능. 2021년 공고 첨부 7/7개가 지금도 내려받아짐
- ⚠️ **발견된 핵심 결함 (미수정)**: NRF 공고 식별자 추출 실패
  - 링크 정보는 onclick이 아니라 `a.title-name`의 `data-post_no`·`data-biz_no` 속성에 있음
  - 결과: 운영 DB NRF 1건만 저장(URL이 목록 주소로 전부 동일 → 중복 처리로 폐기),
    과거 1,720건도 개별 링크 0건, 첨부 수집 0건
  - Phase 17의 "NRF 스크래퍼 수리"는 건수만 검증하고 URL을 검증하지 않았음
  - 올바른 상세 주소: `https://www.nrf.re.kr/biz/notice/view?ac=view&postNo={post_no}&menuNo=362&bizNo={biz_no}`
  - `biz_no`는 사업 고유 번호 → 연도를 넘어 같은 사업을 정확히 묶을 수 있음 (예정일 산출 근거)

## 남은 작업 (우선순위 순) — 2026-09-29 NRF 중심으로 재편

| # | 항목 | 난이도 | 메모 |
|---|------|--------|------|
| 1 | **NRF 식별자·조회 기간 수리 + 5년치 재수집** | ⭐⭐ | 맨 위 "중단 시점 정리"의 원인 A·B. 고장 감지에 서로 다른 URL 수 점검 추가 |
| 2 | **공고 상세·첨부 링크 수집** | ⭐⭐ | 공고문/신청요강/양식/매뉴얼/FAQ 분류, 메일 카드·대시보드 표시 |
| 3 | **요청 시 양식 내려받기** | ⭐ | 지정한 공고(사업)의 첨부만 로컬 폴더로 받는 스크립트 |
| 4 | **예정일 산출을 사업(biz_no) 단위로 재작성** | ⭐⭐⭐ | 제목 정규화 추정 → 사업 번호 기반 |
| 5 | 사업 중심 화면 | ⭐⭐ | 관심 사업별 다음 예정일·지난 공고·최신 양식 |
| 6 | 범위 밖 모듈 정리 | ⭐ | 텔레그램 끄기, 키워드 필터 단순화, 분석 5종 정리, 로컬 FastAPI 동결 |
| - | ~~주간 "준비 알림" 메일~~ | | 4·5번에 흡수 |
| - | ~~정밀 라벨링~~ | | NRF 분야 체계 사용으로 대체 (6번) |

---

## 동의어 사전 업데이트 대기 항목

> 사용자 요청: 작업 중간중간 업데이트 제안 포함할 것

- `보호연구` 그룹: NRF 실제 공고 수집 후 표현 확인 ("기본연구", "우수신진" 등 추가 검토)
- `이공` 그룹: "STEM", "이공계" 등 영문/변형 표현 추가 여부 결정 필요
- NRF 공고 수집 후 자주 등장하는 단어 → 자동 제안 예정

---

## 주요 설정 파일

| 파일 | 내용 |
|------|------|
| `.env` | EMAIL_SENDER, EMAIL_PASSWORD (Gmail 앱 비밀번호) |
| `config/config.yaml` | 스크래핑 주기, 필터 키워드, 알림 on/off |
| `src/filters/synonyms.yaml` | 동의어 사전 (사용자 직접 편집 가능) |
| `.claude/launch.json` | 서버 실행 설정 |

## 현재 수집 현황 (마지막 확인: 2026-05-30)

> 정정 (2026-12-27): 오래된 기록이다. 최신 상태는 맨 위 "중단 시점 정리"를 볼 것.

- NTIS: 10건 (로컬 DB 기준)
- IRIS: 10건 (로컬 DB 기준)
- NRF: 0건 (현재 신규 공모 없음 — 정상)
- 총 로컬 DB: 20건 (전체 detail_fetched = True)
- GitHub Actions DB(캐시): 약 27건 (docs/data/announcements.json 기준, 2026-05-28 19:30Z)
- 알림 이력: 14건 이메일 발송 시도 → 전부 실패 (GitHub Actions Secret 미설정 추정)
- is_relevant=0: 현재 수집된 공고가 과학기술/에너지 분야 → 필터 정상, 단 관련 공고 미수집 상태

## 이메일 알림 실패 분석

> 정정 (2026-12-27): Secret 설정 후 해결된 문제다. 기록으로만 남긴다.

- 14건 모두 `success: False, error: '발송 실패'`
- 원인 추정: GitHub Actions에서 `EMAIL_PASSWORD` Secret이 없거나 만료됨
- 확인 방법: GitHub 저장소 Settings → Secrets → `EMAIL_PASSWORD` 존재 여부 확인
- 참고: 로컬 `.env`에는 비밀번호가 설정되어 있어 로컬 실행은 정상
