# REST API 네이밍 컨벤션

> **범위와 목적**  
> 본 가이드는 Goody 팀이 개발·운영하는 모든 내부‧외부 REST 엔드포인트의 URI 스키마와 쿼리스트링 정책을 통일합니다.  
> 일관된 규칙은 서비스 간 탐색성·테스트 용이성·자동화 수준을 높이고 최종 프로젝트에서 마이크로서비스가 독립적으로 진화할 수 있도록 돕습니다.

---

## 1. 일반 URI 스타일

|규칙|지침|
|---|---|
|**소문자 사용**|경로 전체를 소문자로 작성합니다.|
|**케밥‑케이스**|단어 구분은 하이픈(`-`)을 사용합니다. 스네이크(`_`)·카멜 표기 금지.|
|**복수 명사**|컬렉션 리소스는 복수형으로 작성합니다(`/users`, `/projects`).|
|**확장자 없음**|응답 포맷은 `Content-Type`/`Accept` 헤더로 협상; `.json`·`.xml` 등 파일 확장자 금지.|
|**트레일링 슬래시 없음**|`/users` ✔   `/users/` ✖|
|**리소스 ID**|추측 불가능한 UUIDv4를 권장(`/users/9f2d3…`).|


---

## 2. CRUD 매핑

|HTTP|컬렉션 URI|단일 항목 URI|의미|
|---|---|---|---|
|`GET`|`/tasks`|`/tasks/{taskId}`|목록 또는 단일 조회|
|`POST`|`/tasks`|—|새 항목 생성|
|`PUT`|—|`/tasks/{taskId}`|전체 교체(멱등)|
|`PATCH`|—|`/tasks/{taskId}`|부분 수정|
|`DELETE`|—|`/tasks/{taskId}`|삭제|

---

## 3. 계층 구조 & 관계

- **두 단계 규칙:** 가독성을 위해 중첩 깊이를 2단계 이하로 제한합니다.  
    `/projects/{projectId}/issues` (컬렉션)  
    `/projects/{projectId}/issues/{issueId}` (항목)
    
- **서브리소스 vs. 단일 속성**  
    독립적으로 존재할 수 있는 엔티티는 서브리소스로(`/users/{id}/posts`).  
    1:1 종속 표현은 **단수** 경로 사용(`/users/{id}/avatar`).
    

---

## 4. CRUD 외 액션

- **상태 중심 리소스 선호**  
    `POST /payments/{id}/refunds` 처럼 “결과적 리소스”를 만들고 `POST`로 전송.
    
- **액션 접미사(`:verb`) 사용**  
    리소스로 표현이 힘든 경우:
    
    - `POST /invoices/{id}:send` – 인보이스 이메일 발송
        
    - `POST /users/{id}:activate` – 계정 활성화
        

---

## 5. 쿼리 파라미터 규칙

|목적|패턴|예시|
|---|---|---|
|**필터링**|`?status=active&priority=high`||
|**전문검색**|`?q=deadline`||
|**정렬**|`?sort=created-at,-priority` (앞 `-`는 내림차순)||
|**페이지네이션**|`?page=3&limit=50` 또는 `?offset=100&limit=50`||
|**희소 필드**|`?fields=title,assignee,created-at`||

---

## 6. 버전 관리 전략

1. ~~**헤더 기반(권장 방식)**  
    `Accept: application/vnd.goody.v1+json`~~
    
2. **URI 접두사**  
    `/v1/users`
    

> 리소스 뒤에 버전(`/users/v1`)을 두지 말 것.  
> 구버전은 `Sunset` 헤더로 폐지 일정 공지.

---

## 7. 별칭 경로

- `/users/me` – 현재 인증된 사용자.
    
- `/organizations/current` – JWT 클레임에서 해석.
    

별칭은 정확히 한 리소스만 가리키며 UUID 패턴과 충돌하지 않아야 합니다.

---

## 8. 예약 쿼리 키워드

`page`, `limit`, `offset`, `sort`, `q`, `fields`

도메인 필드 이름으로 재사용 금지.

---

## 9. 오류·성공 응답 포맷

- **Location 헤더** – `201 Created` 시 `Location: /tasks/{id}` 반환.
    
- **Problem + JSON**(RFC 7807) 사용.
    

```json
{
  "type": "https://docs.goody.dev/errors/validation-error",
  "title": "Validation failed",
  "status": 400,
  "detail": "priority는 [low, medium, high] 중 하나여야 합니다.",
  "instance": "/tasks/…"
}
```

---

## 10. 네이밍 체크리스트

1.  모든 명사는 복수·소문자.
    
2.  하이픈(`-`)만 사용, 스네이크/카멜 불가.
    
3.  중첩 깊이 ≤ 2.
    
4.  액션은 `:verb` 접미사.
    
5.  ID는 UUIDv4.
    
6.  트레일링 슬래시·확장자 없음.
    

---

## 11. 전체 흐름 예시

```http
# 생성
POST /projects

# 필터 + 페이지네이션 목록
GET /projects?status=active&sort=-created-at&page=2&limit=25

# 단건 조회
GET /projects/27c3d2b1-4cb0-4fe6-ad03-2ee4e208a111

# 중첩 컬렉션 조회
GET /projects/27c3d2b1-4cb0-4fe6-ad03-2ee4e208a111/issues

# 커스텀 액션
POST /projects/27c3d2b1-4cb0-4fe6-ad03-2ee4e208a111:archive
```

---

## 참고 문헌

- [restfulapi.net – Resource Naming](https://restfulapi.net/resource-naming/)
    
- [Gearheart.io – RESTful API Design Best Practices](https://gearheart.io/blog/restful-api-design-best-practices/)

---
