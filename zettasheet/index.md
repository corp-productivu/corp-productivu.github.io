# ZettaSheet

> 지난달 계산식을 그대로 돌리는 대용량 엑셀 월마감 도구 / Re-runs last month's close on huge Excel sheets in seconds

productivu · https://corp-productivu.github.io/zettasheet/ · productivu@gmail.com

## 한국어

**ZettaSheet** · 제타시트

이번 달 엑셀만 넣으면 지난달 마감 계산이 그대로 돌아갑니다.

- 단계: 파일럿 오픈 (`pilot`)
- 지원 플랫폼: macOS (지원), Windows (지원), Web (지원)

### 요약

- 20만 줄이 넘는 엑셀 파일도 멈추지 않고 2초 만에 열립니다.
- 바뀐 열 이름과 빠진 숫자를 마감 전에 먼저 찾아줍니다.
- 수식이 살아 있는 엑셀과 발표용 PPT 파일로 바로 내보냅니다.

### 달라지는 점

1. 20만 줄짜리 무거운 엑셀 여러 개를 2초 만에 불러옵니다
2. 이번 달 파일만 넣으면 지난달 마감 규칙이 그대로 돕니다
3. 원본 파일은 절대 덮어쓰지 않고 따로 안전하게 보관합니다
4. 임원이 수식을 눌러볼 수 있는 진짜 엑셀·PPT로 뽑아줍니다

### 사양

- 입출력 파일: 입력 .xlsx · .csv → 출력 편집 가능한 .xlsx · .pptx
- 처리 속도: Rust 엔진 · 20만 행 다중 시트 2초 내외 병합
- 데이터 보관: 내 PC 단독 실행 및 사내 전용 설치 지원

### 기능

#### 속도

- 무거운 정산 파일 여러 개를 한꺼번에 올려도 멈추지 않습니다.
- 빠른 Rust 계산 엔진이 수십만 줄 합계를 순식간에 끝냅니다.
- 원본 파일은 건드리지 않아 실수로 숫자가 섞일 일이 없습니다.

#### 월마감

- 지난달에 맞춰 둔 마감 순서를 매달 다시 짤 필요가 없습니다.
- 새 파일에서 바뀐 열 이름이나 빈칸을 먼저 짚어줍니다.
- 버튼 한 번이면 지난달과 똑같은 기준으로 증감표가 나옵니다.

#### 보고서

- 숫자를 그림으로 캡처해서 붙여 넣는 반쪽 보고서가 아닙니다.
- 셀을 누르면 어디서 온 숫자인지 수식과 단위가 다 보입니다.
- 임원 보고용 PPT 장표까지 한 번에 만들어 시간을 아낍니다.

#### 사내 보안

- 회사 매출과 급여 원장을 외부 클라우드에 올리지 않아도 됩니다.
- 내 컴퓨터 안에서만 돌거나 사내 서버에 따로 설치해 씁니다.
- 구독을 멈춰도 그동안 만든 엑셀 파일은 평생 그대로 엽니다.

### 쓰는 순서

1. 이번 달 엑셀 파일 넣기: 정산·재무 원본 파일을 넣으면 바뀐 열과 빈칸을 먼저 잡습니다.
2. 지난달 계산 그대로 돌리기: 저장해 둔 마감 순서대로 합계와 전월 대비 증감을 계산합니다.
3. 엑셀·PPT 보고서 받기: 수식과 출처가 살아 있는 마감 파일 두 개를 바로 내려받습니다.

### 플랜

#### Local Starter · ₩0 / 내 PC 무료 체험

내 컴퓨터에서 실제 마감 엑셀을 넣고 검산과 보고서 추출을 써봅니다.

- 대용량 엑셀 열기 및 빈칸·열 이름 검사
- 기본 시트 합치기 및 요약표 계산
- 편집 가능한 .xlsx · .pptx 내보내기

#### ZettaSheet Pro · 월 ₩29,000 / 얼리버드 특가

매달 반복하는 마감을 저장해 두고 클릭 한 번에 전월 비교까지 끝냅니다.

- 월별 마감 규칙 저장 및 원클릭 재실행
- 전월 대비 증감표 자동 생성
- 월별 확정본 이력 보관
- 실제 마감 파일 1:1 세팅 지원

#### Team · 사내 설치 · 맞춤 견적 / 사내 전용 · 권한 분리

외부 반출이 금지된 재무·정산 팀을 위해 사내 전용 환경을 구축합니다.

- 외부 인터넷 전송 없는 사내 라이선스
- 작성자 · 검토자 권한 분리
- 내보낸 엑셀·PPT 영구 열람 보장

신청·문의는 제품 페이지의 양식이나 이메일로 받습니다.

### 만든 이유

매달 말일마다 VLOOKUP 복붙과 숫자 검산으로 밤새우던 일을 끝내려고 만들었습니다.

### 링크

- [ZettaSheet](https://corp-productivu.github.io/zettasheet/)

## English

**ZettaSheet** · Monthly Excel Close

Drop this month's Excel files and last month's close runs itself.

- Stage: Pilot Open (`pilot`)
- Platforms: macOS (available), Windows (available), Web (available)

### Summary

- Opens 200,000-row Excel files in two seconds without freezing.
- Spots renamed columns and missing numbers before calculation.
- Exports editable .xlsx and .pptx reports with live formulas.

### What changes

1. Loads multi-hundred-thousand-row Excel files in 2 seconds
2. Re-runs last month's closing steps on new files in one click
3. Never overwrites raw source sheets — originals stay untouched
4. Exports real editable .xlsx and .pptx files, not screenshots

### Specs

- Files: In: .xlsx, .csv · Out: editable .xlsx, .pptx
- Speed: Rust core · Joins 200k+ rows in ~2 seconds
- Privacy: Runs locally on your PC or private team server

### Features

#### Speed

- Drop a dozen heavy settlement workbooks with zero lag.
- A native Rust engine crunches multi-sheet joins in seconds.
- Raw files stay locked so stray clicks never corrupt source data.

#### Monthly Replay

- Stop rebuilding the same pivot and lookup steps every month.
- Flags renamed columns or blank cells before running totals.
- One click runs last month's exact rules and variance table.

#### Reports

- No dead screenshot tables pasted onto slides.
- Click any exported cell to see its formula, unit, and source.
- Generates clean PowerPoint summary tables in the same pass.

#### Local Security

- Keep revenue and payroll files off third-party clouds.
- Runs right on your desktop or inside your company network.
- Every workbook you export remains standard Excel forever.

### How it works

1. Drop this month's sheets: Checks column changes and missing cells right on import.
2. Replay last month's close: Runs your saved joins and month-over-month comparisons.
3. Download .xlsx & .pptx: Get editable Excel and PowerPoint files ready to share.

### Plans

#### Local Starter · $0 / Free local desktop

Test multi-sheet checks and report export on your own PC.

- Fast Excel load & column mismatch check
- Multi-sheet joins and summary tables
- Editable .xlsx & .pptx export

#### ZettaSheet Pro · $24 / mo / Early-bird pilot

Save monthly close pipelines and generate MoM decks in one click.

- Saved monthly close rules & 1-click replay
- Automatic month-over-month variance tables
- Locked monthly close history
- 1:1 setup with your real closing sheets

#### Team · Private Setup · Custom / On-premise · Role split

Private setup with editor and read-only reviewer permissions.

- Zero-cloud local & private web license
- Separate editor and auditor roles
- Permanent access to all exported files

Sign-ups and inquiries go through the form on the product page or by email.

### Why we built it

Built to end late-night VLOOKUP copy-paste marathons at month-end close.

### Links

- [ZettaSheet](https://corp-productivu.github.io/zettasheet/)
