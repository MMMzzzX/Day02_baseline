# 코드베이스 분석서 (legacy-v1)

- 작성일: 2026-12-15
- 분석 대상: `backend/main.py`, `backend/test_main.py`, `backend/requirements.txt`, `frontend/src.jsx`, `frontend/index.html`, `frontend/package.json`, `supabase/schema.sql`, `README.md`, `.gitignore`, `backend/.env.example`

## 0. 분석 방법과 검증 수준

| 구분 | 의미 |
|---|---|
| **[코드]** | 소스를 읽고 추론한 동작. 실행으로 확인하지 않았다. |
| **[실행]** | 실제 명령을 실행해 확인한 동작. |
| **[확인 필요]** | 근거가 부족하거나 외부 환경에 따라 달라져 판단을 보류한 항목. |

분석 시점의 환경 확인 결과 **[실행]**:

| 항목 | 결과 |
|---|---|
| Git | `git status` → `fatal: not a git repository`. 저장소와 브랜치 없음 |
| Python / Node / npm | 3.13.17 / v24.19.0 / 11.17.0 (README 요구: Python 3.10+, Node 20+) |
| 백엔드 의존성 | `import fastapi`, `import pydantic` → `ModuleNotFoundError`. 설치되지 않음 |
| 프론트엔드 의존성 | `frontend/node_modules` 없음 |
| `backend/.env` | 없음 (`.env.example`만 있음) |

**pytest, 서버, 프론트엔드는 실행하지 않았다.** 이 문서의 동작 설명은 위 환경 정보를 빼면 모두 [코드] 수준이다.

## 1. 아키텍처

```
[Browser] ──HTTP(JSON)──> [FastAPI :8000] ──supabase-py──> [Supabase Postgres: public.todos]
 frontend/src.jsx           backend/main.py                  supabase/schema.sql
 (Vite dev :5173)
```

| 계층 | 구성 | 근거 |
|---|---|---|
| Frontend | React 19 단일 컴포넌트 `App`. Vite 6 개발 서버. `vite.config`, 라우터, 상태관리 라이브러리, 빌드 대상 설정 없음. `index.html`이 `/src.jsx`를 직접 로드한다. | package.json, index.html, src.jsx |
| Backend | FastAPI 단일 모듈. 라우터, 서비스, 리포지토리 계층 분리 없이 핸들러가 Supabase 쿼리 빌더를 직접 호출한다. Pydantic 모델 `Create`, `Patch`로 요청을 검증한다. 응답 모델(`response_model`)은 없다. | main.py |
| DB | Supabase(Postgres) `public.todos` 테이블 1개. RLS 활성화, 정책 없음. | schema.sql |
| 설정 | `backend/.env`의 `SUPABASE_URL`, `SUPABASE_SECRET_KEY`를 `python-dotenv`로 로드한다. 프론트엔드 API 주소와 CORS 허용 Origin은 코드에 하드코딩되어 있다. | main.py 9~14행, src.jsx, .env.example |

## 2. 구현된 기능 [코드]

| 기능 | Frontend | Backend |
|---|---|---|
| 목록 조회 | 마운트 시 `load()`가 GET을 호출하고 결과로 `items`를 교체한다. | `created_at` 오름차순으로 전체 행을 반환한다. 페이지네이션 없음. |
| 할 일 추가 | 폼 제출 → POST → 입력창 초기화 → `load()` | `completed=False`로 insert하고 생성된 행을 반환한다. |
| 완료 토글 | 체크박스 변경 → `completed`를 반전해 PATCH. **이후 `load()`나 로컬 상태 갱신 없음** | 받은 필드만 update한다. |
| 제목 수정 | **UI 없음** | PATCH로 `title`을 변경할 수 있다. |
| 삭제 | 버튼 → DELETE → `load()` | 삭제된 행이 없으면 404를 반환한다. |

인증, 사용자 구분, 필터, 정렬 변경, 오류 표시 기능은 없다.

## 3. 데이터 흐름 [코드]

### 3.1 추가 (대표 흐름)
1. 사용자가 입력하면 `onChange`가 `title` 상태를 갱신한다.
2. `submit` → `add(e)`: `preventDefault()` 후 `fetch POST http://localhost:8000/api/todos`, body `{"title": title}`. 클라이언트 측 검증은 없다.
3. CORS 미들웨어가 Origin `http://localhost:5173`만 허용한다(사전 요청 포함).
4. FastAPI가 body를 `Create`로 검증한다. `title`이 없거나 문자열이 아니면 422를 반환한다.
5. `Depends(repo)` → `repo()`: 첫 호출에서 `create_client(...).table("todos")`를 만들고 `lru_cache`로 이후 재사용한다.
6. `db.insert({...}).execute().data[0]`을 201로 반환한다.
7. 프론트엔드는 **응답 상태를 확인하지 않고** `setTitle('')`과 `load()`를 실행한다. 목록 전체를 다시 GET으로 받아 다시 렌더링한다.

### 3.2 토글
체크박스 `onChange` → `toggle(t)` → PATCH body `{"completed": !t.completed}`. 응답을 기다린 뒤 아무 후속 처리도 하지 않는다. 체크박스는 `items` 상태에 묶인 controlled input이므로 **화면의 체크 상태는 다음 `load()` 전까지 바뀌지 않을 것으로 추론**된다. 다음 `load()`는 추가, 삭제, 새로고침 때 일어난다. → 결함 후보 D-03

### 3.3 삭제
버튼 → DELETE → `load()`. 응답 상태는 확인하지 않는다.

### 3.4 오류 흐름
- 백엔드 예외(Supabase 연결 실패, 환경 변수 누락 등)는 처리기가 없어 500이 된다.
- 프론트엔드는 `res.ok`를 검사하지 않는다. GET이 비 JSON 500 응답을 받으면 `.json()`이 예외를 던지고, 처리되지 않은 Promise rejection이 된다. JSON 오류 객체(`{"detail": ...}`)를 받으면 `items.map`이 실패할 수 있다. [코드, 확인 필요: 실제 오류 응답 형식]

## 4. 의존 관계

### 4.1 모듈 간
```
index.html ──> src.jsx ──> react, react-dom/client
src.jsx ──(HTTP, 하드코딩 URL)──> backend /api/todos
main.py ──> fastapi, fastapi.middleware.cors, pydantic, uuid, dotenv, supabase, os, functools
main.py:repo() ──> 환경 변수 SUPABASE_URL, SUPABASE_SECRET_KEY ──> Supabase todos 테이블
test_main.py ──> main.app, main.repo (dependency_overrides로 repo를 FakeTable로 대체)
```

### 4.2 백엔드 내부 결합점
| 결합점 | 참조하는 곳 | 의미 |
|---|---|---|
| `repo()` | 4개 핸들러 전부, test_main.py | DB 접근의 단일 주입점. 시그니처나 이름이 바뀌면 테스트 override도 깨진다. |
| `Create` | POST | 제목 검증 규칙이 여기에 있다(현재 타입만 검증). |
| `Patch` | PATCH | `exclude_none` 동작과 결합되어 있다. |
| 응답 형태(Supabase 행 dict) | 프론트엔드 `t.id`, `t.title`, `t.completed` | 응답 모델이 없어 DB 컬럼 이름이 바뀌면 API 응답과 UI가 그대로 영향을 받는다. |

### 4.3 외부 의존성 버전
- `requirements.txt`: 버전 고정 없음. 코드는 Pydantic v2 API(`model_dump`)와 Python 3.10+ 문법(`str | None`)을 전제한다.
- `package.json`: `react ^19`, `react-dom ^19`, `vite ^6`(devDependency가 아닌 dependency). lockfile 없음.

## 5. 기술 부채

| ID | 항목 | 내용 | 근거 |
|---|---|---|---|
| TD-01 | 테스트 부족 | 테스트 2건(POST 검증, PATCH 미존재)뿐이다. GET/DELETE 테스트, 정상 경로 테스트, 프론트엔드 테스트, E2E 테스트가 없다. | test_main.py |
| TD-02 | Test Double 불완전 | `FakeTable`에 `select`, `order`, `delete`가 없어 GET/DELETE는 현재 Test Double로 테스트할 수 없다. | test_main.py 4~8행 |
| TD-03 | URL 중복·하드코딩 | `http://localhost:8000/api/todos`가 src.jsx에 4번 반복된다. 환경 변수나 프록시 설정이 없다. | src.jsx 5~9행 |
| TD-04 | fetch 패턴 중복 | 4개 함수가 같은 fetch, 헤더, 후처리 패턴을 반복한다. | src.jsx |
| TD-05 | 오류 처리 부재 | 프론트엔드는 응답 상태 미확인, 로딩·오류 UI 없음. 백엔드는 Supabase 예외를 처리하지 않는다. | src.jsx, main.py |
| TD-06 | 응답 형태 불일치 | PATCH가 경우에 따라 행 객체 또는 `{"ok": true}`를 반환한다. DELETE는 `{"ok": true}`를 반환한다. 응답 스키마 정의가 없다. | main.py 29~35행 |
| TD-07 | 버전 미고정 | requirements.txt와 package.json(^)에 lockfile이 없다. 재현 가능한 설치를 보장하지 못한다. | requirements.txt, package.json |
| TD-08 | 가독성 | main.py와 src.jsx가 한 줄 함수와 압축 포맷으로 작성되어 있다. 정적 검사 도구(린터, 포매터, 타입 체크)가 없다. | 전체 |
| TD-09 | 모듈 import 시 부작용 | `load_dotenv()`가 import 시점에 cwd 기준으로 실행된다. 실행 위치(`backend/`)에 따라 동작이 달라진다. | main.py 9행 |
| TD-10 | `.gitignore` 중복 | `.env`, `!.env.example` 줄이 중복되어 있다(동작 영향 없음). | .gitignore |
| TD-11 | 정렬 안정성 | `created_at`만으로 정렬해 같은 시각에 생성된 행은 순서가 정해지지 않는다. | main.py 21행 |

## 6. 결함 후보 (수정하지 않음)

| ID | 위치 | 현상 (추론) | 기대 동작 근거 | 상태 |
|---|---|---|---|---|
| D-01 | main.py `Create` / POST | 공백만 있는 제목이 201로 저장된다. 빈 문자열 `""`도 저장된다. | `test_blank_title`이 422를 기대 | 결함 후보, [코드] |
| D-02 | main.py `update()` | 없는 id로 PATCH하면 200 `{"ok": true}`를 반환한다. | `test_missing_update`가 404를 기대. 같은 파일의 DELETE도 404를 반환 | 결함 후보, [코드] |
| D-03 | src.jsx `toggle()` | PATCH 후 목록과 상태를 갱신하지 않아 체크 상태가 화면에 반영되지 않을 것으로 추론된다. | 명세 문서 없음. 다른 변경 함수(`add`, `remove`)는 `load()`를 호출함 | 결함 후보, 기대 동작 **[확인 필요]** |
| D-04 | src.jsx 전반 | 요청이 실패해도 사용자에게 알리지 않는다. `add` 실패 시에도 입력값이 지워진다. | 명세 없음 | **[확인 필요]** (요구사항 여부) |
| D-05 | main.py PATCH | `title`을 공백 문자열로 바꿀 수 있다. | POST와 같은 규칙을 적용할지 명세 없음 | **[확인 필요]** |

README는 "의도된 결함 3건", "초기 Pytest 2건 실패"를 언급한다. D-01과 D-02는 이 2건의 실패 테스트와 대응하는 것으로 추론된다. 실제 실패는 **실행하지 않아 확인되지 않았다**.

## 7. 유지보수 위험 (변경 영향 분석)

| 변경 대상 | 영향 범위 | 위험 |
|---|---|---|
| `repo()` (이름, 시그니처, 캐싱) | 모든 엔드포인트, 테스트 override | 테스트가 `dependency_overrides[repo]`에 의존한다. `lru_cache`로 공유되는 테이블 빌더 객체가 요청 간에 상태를 공유하는지는 **[확인 필요]**(supabase-py 내부 구현에 따름). 환경 변수가 누락되면 첫 요청에서 `KeyError` → 500이 된다. |
| `Create` 검증 강화 | POST, 프론트엔드 `add()` | 프론트엔드가 422를 처리하지 않으므로, 검증을 추가하면 실패가 사용자에게 조용히 무시된다. 기존 데이터 중 새 규칙에 어긋나는 행은 그대로 남는다. |
| PATCH 응답·상태 코드 변경 | 프론트엔드 `toggle()`, 외부 클라이언트(있다면) | 현재 프론트엔드는 PATCH 응답을 사용하지 않아 UI 영향은 작다. 외부 소비자 존재 여부는 **[확인 필요]**. |
| `Patch` 모델 / `exclude_none` | PATCH | `null` 값으로 필드를 비우는 동작이 원래 불가능하다. 이 로직을 바꾸면 빈 patch(422) 판정도 바뀐다. |
| 응답 필드 / DB 컬럼 이름 | GET 응답 → 프론트엔드 렌더링 | 응답 모델이 없어 DB 스키마 변경이 API 계약 변경으로 바로 이어진다. |
| `load()` 및 상태 갱신 방식 | 추가, 삭제, (토글) 모든 UI 갱신 | 토글에 `load()`를 추가하면 요청이 1회 늘어난다. 낙관적 업데이트로 바꾸면 실패 시 롤백 처리가 필요하다. |
| API 주소, 포트, CORS Origin | 프론트엔드 4곳, main.py 1곳 | 한쪽만 바꾸면 CORS 차단이나 연결 실패가 난다. `127.0.0.1`을 쓰면 Origin이 달라 차단된다. |
| `FakeTable` | 백엔드 테스트 전체 | 실제 Supabase 빌더와 동작이 다르다. 예를 들어 insert는 입력 dict를 그대로 반환하고 `id`가 없다. 테스트 통과가 실제 DB 동작을 보장하지 않는다. |
| `schema.sql` | DB, RLS | RLS 정책이 없어 키 종류에 따라 접근이 모두 거부될 수 있다. **[확인 필요]**: 사용하는 키 종류와 RLS 우회 여부. 테이블 삭제와 RLS 해제는 금지(CLAUDE.md). |

## 8. 추가 확인 필요 사항

1. 의존성 설치 후 `python -m pytest -v`의 실제 결과(실패 테스트 수와 실패 내용).
2. 테스트 Supabase 프로젝트에서 `SUPABASE_SECRET_KEY`의 종류와 RLS 우회 여부.
3. 토글 후 화면 미갱신(D-03)의 실제 재현(브라우저).
4. 제목 규칙(빈 문자열, 공백, 최대 길이, PATCH에도 적용할지)의 요구사항.
5. 오류 시 프론트엔드에 기대하는 동작(D-04).
6. 이 API의 외부 소비자 존재 여부(응답 형태를 바꿀 수 있는 범위).
