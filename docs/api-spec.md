# API 구현 및 기대 동작 분석서

- 작성일: 2026-12-15
- 구현 위치: `backend/main.py`
- Base URL: `http://localhost:8000` (README). CORS 허용 Origin: `http://localhost:5173`만.
- 인증: 없음

## 0. 검증 수준과 근거 문서

- **실제 구현 동작은 모두 [코드] 수준이다.** 소스를 읽고 추론했으며, 의존성이 설치되지 않아 서버와 테스트를 실행하지 않았다.
- 별도의 API 명세서(OpenAPI 문서 파일, 요구사항 문서)는 저장소에 **없다**. 기대 동작은 아래 근거에서만 도출했다. 근거가 없으면 **확인 필요**로 기록한다.

| 근거 ID | 문서 | 내용 |
|---|---|---|
| R-T1 | `backend/test_main.py::test_blank_title` | 공백 제목 POST → 422 기대 |
| R-T2 | `backend/test_main.py::test_missing_update` | 존재하지 않는 id PATCH → 404 기대 |
| R-S | `supabase/schema.sql` | `id UUID` PK, `title TEXT NOT NULL`, `completed BOOLEAN NOT NULL DEFAULT FALSE`, `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()` |
| R-F | `frontend/src.jsx` | 프론트엔드가 실제로 사용하는 요청·응답 필드(`id`, `title`, `completed`) |
| R-R | `README.md` | API 주소(`/api/todos`), "초기 Pytest 두 건 실패는 의도된 상태" |

## 1. API 요약

| # | Method | 경로 | 기능 | 성공 상태 | 명세 불일치 |
|---|---|---|---|---|---|
| A1 | GET | `/api/todos` | 할 일 목록 조회 | 200 | 없음 (근거 범위 내) |
| A2 | POST | `/api/todos` | 할 일 생성 | 201 | **있음**: 공백 제목 (R-T1) |
| A3 | PATCH | `/api/todos/{key}` | 제목·완료 여부 부분 수정 | 200 | **있음**: 미존재 id (R-T2) |
| A4 | DELETE | `/api/todos/{key}` | 할 일 삭제 | 200 | 없음 (근거 범위 내) |

공통 Todo 객체(응답, 행 그대로, `response_model` 없음) [코드 + R-S]:
```json
{ "id": "uuid", "title": "string", "completed": false, "created_at": "timestamptz 문자열" }
```

## 2. API별 상세

### A1. GET /api/todos

| 항목 | 내용 |
|---|---|
| 기능 | 전체 할 일 목록 조회 |
| 요청 | 파라미터와 body 없음 |
| 응답 | 200, `Todo[]` |
| 실제 구현 동작 [코드] | `select('*').order('created_at')` → `created_at` 오름차순 전체 행. 페이지네이션과 필터 없음. Supabase 오류 시 처리기가 없어 500. 환경 변수 누락 시 `repo()`에서 `KeyError` → 500. |
| 기대 동작 | 목록을 배열로 반환하며, 각 항목에 `id`, `title`, `completed`가 있다(R-F). 정렬 순서, 빈 목록, 오류 응답 형식은 **확인 필요** |
| 근거 | R-F, R-S |
| 명세 불일치 | 근거 범위에서는 없음 |

### A2. POST /api/todos

| 항목 | 내용 |
|---|---|
| 기능 | 할 일 생성 |
| 요청 | `{"title": string}` (필수). 추가 필드는 무시된다(Pydantic 기본). |
| 응답 | 201, 생성된 `Todo` |
| 실제 구현 동작 [코드] | `title` 누락이나 문자열이 아닌 값 → 422(Pydantic). **`"   "`, `""`도 검증을 통과해** `{title, completed: false}`로 insert → 201과 `data[0]` 반환. 제목 trim이나 길이 제한 없음. insert 결과가 비어 있으면 `IndexError` → 500 [확인 필요: 실제 발생 조건]. |
| 기대 동작 | 공백만 있는 제목 → **422** (R-T1). 빈 문자열, 앞뒤 공백 trim 여부, 최대 길이는 **확인 필요** |
| 근거 | R-T1, R-S(`title NOT NULL`. 빈 문자열은 DB에서 막히지 않음) |
| 명세 불일치 | **있음**: 공백 제목에 기대는 422, 구현은 201로 추론된다. → 결함 후보 D-01 |

### A3. PATCH /api/todos/{key}

| 항목 | 내용 |
|---|---|
| 기능 | 할 일 부분 수정 |
| 요청 | 경로 `key`: UUID. body `{"title"?: string, "completed"?: bool}` |
| 응답 | 200, 수정된 `Todo` **또는** `{"ok": true}` |
| 실제 구현 동작 [코드] | `key`가 UUID 형식이 아니면 422. `model_dump(exclude_none=True)` 결과가 비면(`{}`, 모든 값 `null`) 422 `"Empty patch"`. update 결과 행이 있으면 첫 행 반환. **결과 행이 없으면(미존재 id) 200 `{"ok": true}`**. `title`의 공백 검증 없음. |
| 기대 동작 | 존재하지 않는 id → **404** (R-T2). 빈 patch 422와 응답 형태(행/ok)는 근거 문서가 없어 **확인 필요**. PATCH의 `title`에 POST와 같은 검증을 적용할지 **확인 필요** |
| 근거 | R-T2. 참고: 같은 모듈의 DELETE는 미존재 시 404(일관성은 추론일 뿐 근거로 보지 않음) |
| 명세 불일치 | **있음**: 미존재 id에 기대는 404, 구현은 200 `{"ok": true}`로 추론된다. → 결함 후보 D-02 |

### A4. DELETE /api/todos/{key}

| 항목 | 내용 |
|---|---|
| 기능 | 할 일 삭제 |
| 요청 | 경로 `key`: UUID. body 없음 |
| 응답 | 200 `{"ok": true}` |
| 실제 구현 동작 [코드] | UUID 형식이 아니면 422. 삭제된 행이 없으면 404(`{"detail": "Not Found"}`). 있으면 200 `{"ok": true}`. |
| 기대 동작 | 삭제에 성공하고 이후 목록에서 사라진다(R-F의 `remove` → `load`). 미존재 시 상태 코드와 성공 시 204 여부는 근거가 없어 **확인 필요** |
| 근거 | R-F |
| 명세 불일치 | 근거 범위에서는 없음. 테스트가 없다(`FakeTable`에 `delete` 미구현). |

## 3. 공통 사항

| 항목 | 실제 구현 동작 [코드] | 기대 동작 |
|---|---|---|
| 오류 응답 형식 | FastAPI 기본값 `{"detail": ...}`. 처리되지 않은 예외는 500 | **확인 필요** |
| CORS | `allow_origins=["http://localhost:5173"]`, 메서드와 헤더 전체 허용 | README: localhost와 127.0.0.1 혼용 금지 |
| 문서화 | FastAPI 기본 `/docs`, `/openapi.json` (비활성화 코드 없음) | README: Swagger `http://localhost:8000/docs` |
| 응답 스키마 | 정의 없음. DB 행을 그대로 반환 | **확인 필요** |

## 4. 명세 불일치 요약 (결함 후보, 수정하지 않음)

| ID | API | 입력 | 실제 [코드] | 기대 | 근거 |
|---|---|---|---|---|---|
| D-01 | POST /api/todos | `{"title": "   "}` | 201, 저장됨 | 422 | R-T1 |
| D-02 | PATCH /api/todos/{key} | 미존재 UUID, `{"completed": true}` | 200 `{"ok": true}` | 404 | R-T2 |

API 외 결함 후보(프론트엔드 토글 미갱신 D-03 등)는 `docs/codebase-analysis.md` 6절에 정리했다.

## 5. 확인 필요 목록

1. 빈 문자열 제목, 앞뒤 공백 trim, 최대 길이 규칙
2. PATCH `title`에도 POST 검증을 적용할지
3. PATCH 응답 형태 통일 여부(항상 Todo 반환 등)
4. GET 정렬 기준과 페이지네이션 요구 여부
5. DELETE 성공 상태 코드(200 vs 204)와 응답 body
6. 오류 응답 형식 표준
7. 위 모든 [코드] 추론의 실제 실행 확인(pytest, Swagger 또는 HTTP 호출)
