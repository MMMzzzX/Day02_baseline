# legacy-v1 — DAY 02 실습 시작본

기존 ToDo 시스템을 분석하고 수정하는 Brownfield 실습용이다. 세 가지 의도된 결함은 수정하지 않았다. 운영 배포 금지. 초기 ZIP에는 CLAUDE.md가 없다. MODULE 00의 STEP 00에서 Claude Code /init 및 프로젝트 탐색으로 직접 생성하고 검토·승인한다. docs/progress.md는 초기 상태 기록이다.

## 준비
- Python 3.10 이상, Node.js 20 이상, Git, Claude Code.
- 별도 테스트 Supabase 프로젝트에서 승인 후 supabase/schema.sql 적용. 기존 테이블 삭제 금지. RLS 유지. 서버 전용 키만 backend/.env에 저장한다.
- Windows PowerShell: `Copy-Item backend/.env.example backend/.env` (프로젝트 루트에서 실행). macOS/Linux: `cp backend/.env.example backend/.env`.
- SUPABASE_URL, SUPABASE_SECRET_KEY를 테스트 프로젝트 값으로 설정한다. 실제 값은 커밋하지 않는다.

## Backend (터미널 1)
```bash
cd backend
python -m pip install -r requirements.txt
python -m pytest -v
python -m uvicorn main:app --reload --port 8000
```
초기 Pytest 두 건의 실패는 의도된 상태다. 의존성 설치 오류는 결함 재현으로 간주하지 않는다. 테스트 대역은 실제 DB를 사용하지 않는다.

## Frontend (터미널 2)
```bash
cd frontend
npm install
npm run dev -- --host localhost --port 5173 --strictPort
```
http://localhost:5173 접속. API는 http://localhost:8000/api/todos, Swagger는 http://localhost:8000/docs. localhost와 127.0.0.1 혼용 금지.

## 실습 순서
STEP 00 컨텍스트 초기화 → 01 분석 → 02 Baseline → 03 재현 및 원인 분석 → 04 수정 계획 승인 → 05 RED → 06 수정 → 07 재테스트 → 08 회귀 → 09 리팩토링 및 Gate 1 → 10 승인 후 커밋(day2-am).

초기 Git 커밋과 day2-baseline 태그는 STEP 02에서 한 번만 생성한다. 기존 저장소이면 상태를 먼저 확인한다. 오후 STEP 11~28에서 Command, Skill, Hook, MCP, Loop, 문서, Git/CI를 추가한다. DAY 01 하네스 정의는 필요 시 복사하되 소스와 .env를 덮어쓰지 않는다. Playwright 테스트는 오전 STEP 05에서 확보한다. 미실행 검사는 PASS로 기록하지 않는다.

이 배포본에는 수정 정답, 완성 하네스, 실제 키, Git 이력, 신규 기능 구현이 포함되지 않는다.
