# 이정환 · 백엔드 개발자

스터디에서 겪은 불편을 바탕으로 일정 관리 서비스를 만들고 운영합니다. 팀에서는 AI 분석이 늦어져도 일기를 저장할 수 있도록 설계하고, AI 코드 리뷰가 인용한 근거를 검증하는 과정을 자동화했습니다.

[이메일](mailto:dev.miniberry@gmail.com) · [기술 블로그](https://miniberry-coding.tistory.com/) · Java · Spring Boot · PostgreSQL · MySQL

아래 수치는 2026년 12월 15일에 공개 코드와 합성 데이터로 진행한 로컬 실험 결과입니다.

## [오늘, 공유함](https://github.com/ljh8450/oneul-shareroom): 스터디 일정과 개인 할 일을 한 화면에서 관리하는 플래너

**핵심 기여** · 개인 프로젝트로 기획부터 운영까지 맡았습니다. React 화면과 Spring Boot API를 구현하고 Supabase의 PostgreSQL을 설계했습니다. 웹과 서버를 하나의 Docker 이미지로 묶어 Render에 배포했습니다. [서비스 열기](https://oneul-shareroom.onrender.com/) · [배포 #35](https://github.com/ljh8450/oneul-shareroom/pull/35) · [운영 반영 #176](https://github.com/ljh8450/oneul-shareroom/pull/176)

### 문제 해결

1. **팀을 떠난 뒤에도 개인 기록을 보존했습니다.** 같은 준비물을 두 세션에서 동시에 담아도 개인 할 일은 **1개**만 생성됩니다. 강제 제외와 자진 탈퇴를 각각 재현해 할 일 2개의 개인 메모와 완료 상태가 유지되고 팀 출처와 기한은 가려지는 것을 확인했습니다. [PR #27](https://github.com/ljh8450/oneul-shareroom/pull/27)
2. **느린 푸시 전송이 저장을 막는 원인을 찾았습니다.** 연결 풀을 분리해도 계정 잠금이 남아 전송을 트랜잭션 밖으로 옮겼습니다. 공급자 지연 120ms 조건에서 같은 계정의 DB 쓰기 p95가 **130.20ms에서 2.50ms**로 줄었습니다. [PR #77](https://github.com/ljh8450/oneul-shareroom/pull/77)
3. **서버가 정상이어도 실패하는 저장 요청을 추적했습니다.** 사용자와 운영자가 같은 요청 번호로 장애를 찾게 했습니다. 헬스 체크가 200인 상태에서 저장 실패 2건에 서로 다른 요청 번호가 발급됐고, 복구 후 재시도는 201로 성공했습니다. [PR #76](https://github.com/ljh8450/oneul-shareroom/pull/76) · [복구 검증 #82](https://github.com/ljh8450/oneul-shareroom/pull/82)

## [드레스코드](https://github.com/dress-code-team): 웨딩드레스 피팅 기록을 취향과 별점으로 비교하는 서비스

**핵심 기여** · 개발 중인 팀 프로젝트입니다. 프론트엔드와 백엔드가 같은 명세를 바탕으로 AI와 협업하는 방식을 제안하고, GitHub Actions에서 AI 코드 리뷰와 팀원 승인을 연결했습니다.

### 문제 해결

1. **두 저장소가 서로 다른 명세를 읽는 문제를 해결했습니다.** 요구사항과 OpenAPI, 화면 설계를 담은 `context`를 Git 서브모듈로 연결했습니다. 두 저장소가 가리키는 버전을 맞추자 리뷰 참조 문서 8개 중 내용이 다른 문서가 **1개에서 0개**로 줄었습니다. [백엔드 #4](https://github.com/dress-code-team/backend/pull/4) · [프론트엔드 #4](https://github.com/dress-code-team/frontend/pull/4) · [동기화 #43](https://github.com/dress-code-team/backend/pull/43) / [동기화 #27](https://github.com/dress-code-team/frontend/pull/27)
2. **새 커밋에 이전 승인이 적용되지 않도록 했습니다.** AI가 독립 검토와 교차 검토를 마치면 최신 커밋에 대한 팀원의 승인을 확인합니다. 승인 조건 72개 조합을 두 저장소에서 각각 검증했습니다. 총 **144건** 중 요건을 충족한 2건만 통과했습니다. [백엔드 #34](https://github.com/dress-code-team/backend/pull/34) · [프론트엔드 #16](https://github.com/dress-code-team/frontend/pull/16)
3. **AI가 DB 제약을 놓쳐 중복 키를 경고한 원인을 추적했습니다.** 변경 파일 밖에 있던 Flyway SQL도 같은 커밋에서 찾아 인용과 대조했습니다. SQL 근거가 빠지거나 잘못된 5건 중 수동 검토로 분류한 사례가 **0건에서 5건**으로 늘었습니다. [이슈 #39](https://github.com/dress-code-team/backend/issues/39) · [PR #40](https://github.com/dress-code-team/backend/pull/40)

## [마음부적](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE): 일기로 감정을 기록하고 걱정을 태워 응원 문구를 간직하는 서비스

**핵심 기여** · 백엔드 파트장으로 제품 개발을 이끌었습니다. 외부 AI가 실패해도 원문을 보존하도록 분석 흐름을 설계했고, 부적을 발급할 때 매번 이미지를 생성하는 초기 구상을 사전 제작한 도안으로 바꾸자고 제안했습니다. [설계 이슈 #5](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/issues/5) · [서비스 화면](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/blob/c6472932d9f705a2b35a71b2417d169f9b52b8da/README.md)

### 문제 해결

1. **기능마다 반복되던 OpenAI 요청과 오류 처리를 통합했습니다.** 일기·소각·리포트가 공통 `AiGateway`를 사용합니다. 모의 요청 **120건** 중 인증·권한 오류 40건은 즉시 중단했고, 두 번째에 성공하도록 설정한 429·500 응답 40건은 한 번씩 재시도했습니다. [PR #15](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/15)
2. **늦은 분석 결과가 수정한 일기를 덮는 문제를 막았습니다.** 일기와 소각 기록은 저장이 확정된 뒤 비동기로 분석합니다. 일기의 입력 버전을 비교해 수정 이전 결과 **300건을 모두 차단**하고 최신 결과 300건을 반영했습니다. [PR #7](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/7) · [PR #21](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/21)
3. **부적 발급 단계의 추가 AI 호출을 없앴습니다.** 소각 분석 때 도안 13종 중 하나와 네 글자 문구를 정해 DB에 저장합니다. 모의 저장소에서 발급 52건을 시험한 결과, 52건 모두 발급됐고 추가 AI 호출은 **0회**였습니다. [이슈 #29](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/issues/29) · [PR #37](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/37)

<details>
<summary>직접 구현한 기능에서 AI 분석을 시작하는 API 6개</summary>

| 요청 | 분석이 시작되는 조건 |
| --- | --- |
| `POST /api/diaries` | 새 일기를 저장한 뒤 |
| `PATCH /api/diaries/{diaryId}` | 본문 또는 선택한 감정이 바뀐 경우 |
| `POST /api/burnings` | 소각할 기억을 저장한 뒤 |
| `POST /api/reports/{reportId}/regenerate` | 해당 주에 일기가 있는 경우 |
| `POST /api/reports/monthly/generate` | 해당 월에 일기가 있는 경우 |
| `POST /api/reports/monthly/{reportId}/regenerate` | 해당 월에 일기가 있는 경우 |

리포트를 만들 일기가 없으면 외부 호출 없이 안내 문구를 반환합니다. [주간 재생성 코드](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/commit/0ef3850f0ccadb911c066d3c44496f02df29ee45) · [월간 리포트 코드](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/commit/ba686ae97afa6b006b0090b316eeb0a44610d17d)

</details>

<details>
<summary>실험 조건과 측정 범위</summary>

- **오늘, 공유함** · PostgreSQL 17.12에서 연결 4개로 푸시 작업자 1개, 같은 계정 쓰기 2건, 다른 계정 읽기 2건을 병행했습니다. 1회 예열 후 방식별 20회 반복해 쓰기 40건의 95백분위 시간을 비교했습니다. [경합 실험 코드](https://github.com/ljh8450/oneul-shareroom/blob/22325e9e1a1476adde98a6224cd790fdedad1572/backend/src/test/java/com/oneul/shareroom/push/PushTransactionComparisonTest.java)
- **드레스코드** · Git 객체를 비교하고 [백엔드](https://github.com/dress-code-team/backend/pull/48)와 [프론트엔드](https://github.com/dress-code-team/frontend/pull/28)의 승인 함수를 같은 72개 조합으로 각각 실행했습니다. GitHub와 AI 응답은 모의 데이터이며 모델의 정확도는 측정하지 않았습니다.
- **마음부적** · [PR #37 기준 코드](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/tree/e1b326df4ed7ad3d5265b4fb39da6c4791899419)에서 HTTP 응답, 분석 도착 순서, 저장소 반환값을 제어했습니다. 부적은 도안별 4회씩 발급했습니다. 소각 분석 자체의 호출과 실제 청구 금액은 비교에서 제외했습니다.

</details>

<details>
<summary>활동과 경험</summary>

| 기간 | 활동 |
| --- | --- |
| 2025.09 – 현재 | IT-Cotato · 백엔드 파트 |
| 2025.03 – 2025.08 | WeIT · 데이터 분석 |
| 2024.07 – 2024.09 | Onso FutuRES College · 지속가능한 미래 인재 양성 과정 |
| 2023.09 – 2024.02 | Timing4All · 파트타임 개발 |

</details>
