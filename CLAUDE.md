# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

기존 ToDo 시스템(legacy-v1)을 분석하고 수정하는 Brownfield 실습 프로젝트다. 의도된 결함이 포함된 상태로 배포되었으며, 운영 배포는 금지한다.

## 명령어

Backend (`backend/`에서 실행):
```bash
python -m pip install -r requirements.txt
python -m pytest -v                                  # 전체 테스트
python -m pytest test_main.py::<테스트함수명> -v      # 단일 테스트
python -m uvicorn main:app --reload --port 8000
```

Frontend (`frontend/`에서 실행):
```bash
npm install
npm run dev -- --host localhost --port 5173 --strictPort
npm run build
```

- 접속 주소는 `localhost`만 사용한다(`127.0.0.1` 혼용 금지). CORS는 `http://localhost:5173`만 허용하고, 프론트엔드는 API 주소 `http://localhost:8000`을 하드코딩한다.
- API: http://localhost:8000/api/todos, Swagger: http://localhost:8000/docs
- 린터·포매터·프론트엔드 테스트 러너는 구성되어 있지 않다.
- 환경 변수: `backend/.env.example`을 `backend/.env`로 복사한 뒤(PowerShell: `Copy-Item backend/.env.example backend/.env`) `SUPABASE_URL`, `SUPABASE_SECRET_KEY`에 테스트 프로젝트 값을 넣는다. 서버 전용 키는 `backend/.env`에만 둔다.
- 요구 버전: Python 3.10+, Node.js 20+.

## 아키텍처

3계층 구조이며 계층마다 파일이 하나다.

- **`frontend/src.jsx`**: Vite와 React 19로 만든 단일 컴포넌트다. 별도 `vite.config` 없이 `index.html`이 `/src.jsx`를 직접 로드한다. 생성·수정·삭제 뒤 `load()`로 목록 전체를 다시 가져온다.
- **`backend/main.py`**: FastAPI이며 `/api/todos`에 GET, POST(201), PATCH `/{id}`, DELETE `/{id}`를 제공한다. 경로의 `id`는 UUID로 검증한다. DB 접근은 `repo()` 의존성 하나로 주입된다. `repo()`는 `@lru_cache`로 Supabase `todos` 테이블 핸들을 캐싱한다.
- **`supabase/schema.sql`**: `public.todos` 테이블(id UUID, title, completed, created_at)을 만들고 RLS를 활성화한다. RLS 정책(POLICY)은 정의되어 있지 않다. 백엔드는 `SUPABASE_SECRET_KEY` 환경 변수의 키로 접속한다(키 종류와 RLS 적용 여부는 실제 테스트 프로젝트에서 확인).

### 테스트 구조

`backend/test_main.py`는 실제 DB를 쓰지 않는다. `app.dependency_overrides[repo] = FakeTable`로 Supabase 테이블을 Test Double로 대체하며, `FakeTable`은 Supabase 쿼리 빌더 체인(`insert`/`update`/`eq`/`execute` 등)을 흉내 낸다. 테스트할 엔드포인트가 쓰는 체인 메서드가 `FakeTable`에 없으면 Test Double에 추가한다.

## 개발 규칙

- 기존 정상 기능과 API 계약(경로, 메서드, 상태 코드, 요청·응답 형태)을 보존한다.
- 코드를 수정하기 전에 원인과 영향 범위를 분석한다.
- 수정 계획을 제시하고 사용자 승인을 받은 뒤 수정한다.
- 필요한 최소 범위만 변경한다. 요청하지 않은 기능은 구현하지 않는다.
- 리팩토링할 때는 외부 동작을 유지한다.

## 테스트 규칙

- 코드를 수정하기 전에 결함을 재현하는 실패 테스트를 확보한다.
- 수정 후 재테스트와 회귀 테스트를 수행한다.
- 기존 테스트를 임의로 삭제하거나 기대값을 변경하지 않는다.
- 단위 테스트와 DB 의존성을 격리하는 테스트에서는 실제 DB 대신 Test Double을 사용한다.
- 실제 DB 연동 검증은 별도의 테스트 Supabase 프로젝트에서 한다. 운영 DB에는 접근하지 않는다.
- 환경 오류와 애플리케이션 결함을 구분한다. 의존성 설치 오류나 환경 변수 누락은 결함 재현으로 보지 않는다.
- 실행하지 않은 테스트와 검사는 PASS로 기록하지 않는다.

## 문서 관리 규칙

- 분석과 테스트 결과는 `docs/`에 기록한다. 진행 상태와 증거 경로는 `docs/progress.md`에서 관리한다.
- 코드를 변경할 때 관련 명세(README.md, `docs/`, API 계약)도 바꿔야 하는지 확인한다.
- 요구사항과 명세 변경은 사용자 승인을 받은 뒤 수행한다.
- 실제로 확인한 정보와 검증 결과만 기록한다.

## Git 및 보안 규칙

- 작업 전에 Git 상태와 현재 브랜치를 확인한다.
- 기존 사용자의 변경사항을 임의로 덮어쓰지 않는다. 외부 하네스 정의를 가져올 때도 소스와 `.env`는 덮어쓰지 않는다.
- Commit, Push, PR Merge는 승인을 받은 뒤 수행한다. Commit 전에 변경 내용, 테스트 결과, 커밋 메시지를 제시한다.
- 운영 배포는 하지 않는다.
- API Key와 환경 변수의 실제 값을 출력, 기록, 커밋하지 않는다(`.env`는 `.gitignore` 대상).
- `SUPABASE_SECRET_KEY`는 서버 전용이다. `backend/.env`에만 두고 프론트엔드 코드나 브라우저로 전달되는 설정에 넣지 않는다.
- 파일 삭제, DB 데이터 삭제, DB 구조 변경, 강제 Push, Git 이력 재작성은 사용자 승인을 받은 뒤 수행한다.
- 스키마는 승인을 받은 뒤 별도 테스트 Supabase 프로젝트에만 적용한다. 기존 테이블 삭제와 RLS 해제는 하지 않는다.
