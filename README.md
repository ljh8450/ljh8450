# 이정환 | 백엔드 개발자

**사용자의 다음 행동까지 생각하는 백엔드 개발자입니다.** 일기를 고치면 최신 글에 맞는 답장만 남도록 했습니다. 스터디를 떠나도 개인 메모는 이어서 볼 수 있게 설계했습니다.

[기술 블로그](https://miniberry-coding.tistory.com/) / [이메일](mailto:dev.miniberry@gmail.com)

## 기술 스택

- **백엔드**　Java / Spring Boot / Spring Data JPA / Spring Security
- **데이터베이스**　PostgreSQL / MySQL
- **배포와 운영**　Docker / GitHub Actions / AWS EC2 / Render
- **프론트엔드**　TypeScript / React

## [오늘, 공유함](https://github.com/ljh8450/oneul-shareroom): 스터디 일정과 개인 할 일을 한 화면에서 관리하는 플래너

**핵심 기여**　스터디 일정과 준비물을 여러 앱에서 찾는 불편을 해결하기 위해 시작한 개인 프로젝트입니다. 기획부터 개발과 운영까지 직접 맡았습니다. React 화면과 Spring Boot API를 구현하고 Supabase의 PostgreSQL을 설계했습니다. 웹과 서버를 하나의 Docker 이미지로 묶어 Render에 배포했습니다. [서비스 열기](https://oneul-shareroom.onrender.com/) / [배포 #35](https://github.com/ljh8450/oneul-shareroom/pull/35) / [운영 반영 #176](https://github.com/ljh8450/oneul-shareroom/pull/176)

<details open>
<summary><strong>서비스 아키텍처 | Render 단일 컨테이너와 외부 상태 점검</strong></summary>

![웹과 Android에서 Render로 보낸 요청을 Spring Boot가 처리합니다. 데이터와 세션은 Supabase에 저장하고 Cloudflare Workers가 10분마다 서버 상태를 점검합니다.](assets/architecture/oneul.png)

GitHub Actions에서 PR을 검사합니다. 병합한 코드는 Render에서 수동으로 배포합니다.

</details>

### 문제 해결

1. **팀을 떠난 뒤에도 개인 기록을 보존했습니다.** 같은 준비물을 두 세션에서 동시에 담아도 개인 할 일은 **1개**만 생성됩니다. 강제 제외와 자진 탈퇴를 각각 재현해 개인 메모와 완료 상태는 남고 팀 출처와 기한은 가려지는 것을 확인했습니다. [PR #27](https://github.com/ljh8450/oneul-shareroom/pull/27)
2. **느린 푸시 전송이 저장을 막는 원인을 찾았습니다.** 연결 풀을 분리해도 계정 잠금이 남아 전송을 트랜잭션 밖으로 옮겼습니다. 공급자 응답을 120ms 지연시킨 로컬 실험에서 같은 계정의 DB 쓰기 p95가 **130.20ms에서 2.50ms**로 줄었습니다. [PR #77](https://github.com/ljh8450/oneul-shareroom/pull/77)
3. **서버가 정상이어도 실패하는 저장 요청을 추적했습니다.** 사용자와 운영자가 같은 요청 번호로 장애를 찾게 했습니다. 장애를 재현하자 헬스 체크가 200인 상태에서 저장 실패 2건에 서로 다른 요청 번호가 발급됐습니다. 복구 후 재시도에서 201을 확인했습니다. [PR #76](https://github.com/ljh8450/oneul-shareroom/pull/76) / [복구 검증 #82](https://github.com/ljh8450/oneul-shareroom/pull/82)

## [드레스코드](https://github.com/dress-code-team): 웨딩드레스 피팅 기록을 취향과 별점으로 비교하는 서비스

**핵심 기여**　현재 개발 중인 팀 프로젝트입니다. 프론트엔드와 백엔드가 같은 명세를 바탕으로 AI와 협업하는 방식을 제안했습니다. GitHub Actions에서 AI 코드 리뷰와 팀원 승인을 연결했습니다.

<details>
<summary><strong>서비스 아키텍처 | CloudFront에서 웹과 API 요청을 나누는 방식</strong></summary>

![CloudFront에서 정적 웹 요청은 비공개 S3로 보냅니다. API 요청은 EC2에서 Docker Compose로 실행하는 Caddy와 Spring Boot로 전달합니다.](assets/architecture/dress.png)

피팅 기록은 RDS MySQL에 저장합니다. 생성 이미지는 EC2의 Docker 볼륨에 보관해 컨테이너를 교체해도 유지됩니다.

</details>

### 문제 해결

1. **두 저장소가 서로 다른 명세를 읽는 문제를 해결했습니다.** 요구사항과 OpenAPI 및 화면 설계를 담은 `context`를 Git 서브모듈로 연결했습니다. 두 저장소가 가리키는 버전을 맞추자 리뷰 참조 문서 8개 중 내용이 다른 문서가 **1개에서 0개**로 줄었습니다. [백엔드 #4](https://github.com/dress-code-team/backend/pull/4) / [프론트엔드 #4](https://github.com/dress-code-team/frontend/pull/4) / [동기화 #43](https://github.com/dress-code-team/backend/pull/43) / [동기화 #27](https://github.com/dress-code-team/frontend/pull/27)
2. **새 커밋에 이전 승인이 적용되지 않도록 했습니다.** AI가 독립 검토와 교차 검토를 마치면 최신 커밋에 대한 팀원의 승인을 확인합니다. [백엔드](https://github.com/dress-code-team/backend/pull/48)와 [프론트엔드](https://github.com/dress-code-team/frontend/pull/28)에서 승인 조건을 각각 72가지로 조합해 모의 검증했습니다. 총 **144건** 중 요건을 충족한 2건만 통과했습니다. [백엔드 #34](https://github.com/dress-code-team/backend/pull/34) / [프론트엔드 #16](https://github.com/dress-code-team/frontend/pull/16)
3. **AI가 DB 제약을 놓쳐 중복 키를 경고한 원인을 추적했습니다.** 변경 파일 밖에 있던 Flyway SQL도 같은 커밋에서 찾아 인용과 대조했습니다. SQL 근거가 빠지거나 잘못된 모의 사례 5건 중 수동 검토로 분류한 사례가 **0건에서 5건**으로 늘었습니다. [이슈 #39](https://github.com/dress-code-team/backend/issues/39) / [PR #40](https://github.com/dress-code-team/backend/pull/40)

## [마음부적](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE): 일기로 감정을 기록하고 걱정을 태워 응원 문구를 간직하는 서비스

**핵심 기여**　백엔드 파트장으로 제품 개발을 이끌었습니다. 외부 AI가 실패해도 원문을 보존하도록 분석 흐름을 설계했습니다. 부적은 미리 만든 도안에 개인별 문구를 넣어 발급하자고 제안했습니다. [설계 이슈 #5](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/issues/5) / [서비스 화면](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/blob/c6472932d9f705a2b35a71b2417d169f9b52b8da/README.md)

<details>
<summary><strong>서비스 아키텍처 | 2026년 8월 운영 당시의 EC2와 S3 구성</strong></summary>

![Route 53에서 주소를 조회하고 Nginx를 거쳐 EC2의 Spring Boot로 요청합니다. 일기는 RDS MySQL에 저장하고 사진은 서명 URL로 S3에 직접 올립니다.](assets/architecture/maeum.png)

GitHub Actions에서 SSH로 EC2에 접속한 뒤 서버에서 Gradle로 JAR을 빌드하고 직접 실행했습니다.

</details>

### 문제 해결

1. **기능마다 반복되던 OpenAI 요청과 오류 처리를 통합했습니다.** 일기와 소각 및 리포트가 공통 `AiGateway`를 사용합니다. 모의 요청 **120건** 중 인증 또는 권한 오류 40건은 즉시 중단했습니다. 429 또는 500 뒤 정상 응답을 준 40건은 한 번씩 재시도했습니다. [PR #15](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/15)
2. **늦은 분석 결과가 수정한 일기를 덮는 문제를 막았습니다.** 일기와 소각 기록은 저장이 확정된 뒤 비동기로 분석합니다. 입력 버전을 비교하는 모의 시험에서 수정 이전 결과 **300건을 모두 차단**하고 최신 결과 300건을 반영했습니다. [PR #7](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/7) / [PR #21](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/21)
3. **부적 발급 단계의 추가 AI 호출을 없앴습니다.** 소각 분석 때 도안 13종 중 하나와 네 글자 문구를 정해 DB에 저장합니다. 모의 저장소에서 부적 52건을 발급하는 동안 추가 AI 호출은 **0회**였습니다. [이슈 #29](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/issues/29) / [PR #37](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/37)

## 경험 및 수상

### 활동과 교육

- **2026.09 – 현재**　청년취업사관학교 새싹(SeSAC) / AI 네이티브 Java 백엔드 과정 참여 중
- **2025.09 – 2026.08**　코테이토(COTATO) 12기 및 13기 / 백엔드 개발 / CS 교육 / TypeScript 스터디
- **2025.03 – 2025.08**　WeIT / 데이터 분석 프로젝트
- **2024.07 – 2024.09**　Onso FutuRES College / 지속가능한 미래 인재 양성 과정
- **2023.09 – 2024.02**　Timing4All / 프리랜서 개발자로 웹사이트 운영과 메타버스 플랫폼 개발

### 수상 경력

- **2026.07　COTATO 해커톤 우수상** / [MME 대진 생성](https://github.com/8th-COKERTHON/server-team6/pull/9)<br>
  에피소드 5개로 중복 없는 10경기를 만들고 재접속하면 진행 중인 대진을 이어가도록 구현했습니다.
- **2026.06　Tishoo 해커톤 우수상** / BenePicker<br>
  [홈](https://github.com/BenePicker/BenePicker/pull/14)에서는 가까운 혜택을 최대 20건까지 조회하고 [지도](https://github.com/BenePicker/BenePicker/pull/25)에서는 매장마다 최신 유효 혜택 한 건만 보여 주도록 API를 나눴습니다.
- **2024.08　현대차정몽구재단 프로젝트 우수상** / EcoCycle<br>
  직접 설문을 진행하고 자영업자에게 연락했습니다. 매장 아르바이트생도 인터뷰했습니다. 조사 결과를 바탕으로 마감 임박 식품 거래 플랫폼을 기획하고 프로토타입을 제작했습니다.
