# 이정환 | 백엔드 개발자

**프로덕트의 품질을 책임지고 팀의 개발 환경을 함께 고민합니다.**

사용자가 겪는 불편부터 팀과 함께 살핍니다. 기능은 작게 나눠 만들고 서비스는 처음부터 끝까지 써 봅니다.

[**포트폴리오 보기**](https://ljh8450.github.io/) / [PDF 다운로드](https://ljh8450.github.io/LeeJunghwan-Portfolio.pdf) / [기술 블로그](https://miniberry-coding.tistory.com/) / [이메일](mailto:dev.miniberry@gmail.com)

## 기술 스택

- **백엔드**　Java / Spring Boot / Spring Data JPA / Spring Security
- **데이터베이스**　PostgreSQL / MySQL
- **배포와 운영**　Docker / GitHub Actions / AWS EC2 / Render
- **프론트엔드**　TypeScript / React

## [오늘, 공유함](https://github.com/ljh8450/oneul-shareroom) | 스터디 일정과 개인 할 일을 잇는 하루 플래너

**개인 개발 및 운영**　2026.11 – 현재 / [서비스 열기](https://oneul-shareroom.onrender.com/) / [화면과 기술 사례](https://ljh8450.github.io/#folio-3)

**핵심 기여**　기획부터 배포와 운영까지 혼자 맡았습니다. 스터디 준비자료를 내 할 일에 담으면 개인 일정과 함께 볼 수 있도록 React 화면과 Spring Boot API를 구현했습니다. PostgreSQL 데이터베이스를 설계하고 웹과 서버를 [하나의 Docker 이미지로 배포](https://github.com/ljh8450/oneul-shareroom/pull/35)했습니다.

<details open>
<summary><strong>서비스 아키텍처 | Render 단일 컨테이너와 외부 상태 점검</strong></summary>

![웹과 Android에서 Render로 보낸 요청을 Spring Boot가 처리합니다. 데이터와 세션은 Supabase에 저장하고 Cloudflare Workers가 10분마다 서버 상태를 점검합니다.](assets/architecture/oneul.png)

GitHub Actions에서 PR을 검사합니다. 병합한 코드는 Render에서 수동으로 배포합니다.

</details>

### 문제 해결

1. **같은 준비자료를 동시에 담아도 할 일은 하나만 생깁니다.** 사용자 ID와 준비자료 ID 조합에 유일성 제약을 걸었습니다. [두 세션에서 동시에 저장](https://github.com/ljh8450/oneul-shareroom/pull/27)했을 때 두 요청 모두 같은 할 일 ID를 받았습니다. 스터디를 떠나면 팀 정보는 숨기고 개인 메모와 완료 상태는 보존합니다.
2. **푸시 전송이 할 일 저장을 지연시키는 문제를 해결했습니다.** 외부 응답을 기다리는 동안 계정 행이 잠겨 있어 [전송 전에 트랜잭션을 끝내도록 변경](https://github.com/ljh8450/oneul-shareroom/pull/77)했습니다. 외부 응답을 120ms 늦춘 로컬 실험에서 같은 계정의 DB 쓰기 p95가 **130.20ms에서 2.50ms**로 줄었습니다.
3. **앱을 다시 열 때마다 로그인해야 한다는 [제보](https://github.com/ljh8450/oneul-shareroom/issues/158)를 받았습니다.** 인증 후 [서버 세션과 쿠키의 만료 기간을 맞췄습니다](https://github.com/ljh8450/oneul-shareroom/pull/161). 배포 후 PC에서 탭을 닫고 새 탭을 열어 [재인증 없이 프로필에 접속](https://github.com/ljh8450/oneul-shareroom/pull/161#issuecomment-7677473808)했습니다.

## [마음부적](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE) | 걱정을 태우고 응원 문구를 간직하는 감정 일기

**백엔드 파트장**　2026.05 – 2026.08 / [화면과 기술 사례](https://ljh8450.github.io/#folio-7)

**핵심 기여**　제품 개발을 이끌며 팀의 AI 연동 기준을 정했습니다. AI 응답이 늦어도 원문을 보존하도록 일기 저장과 분석을 분리했습니다. 부적은 미리 제작한 도안에 개인별 문구를 넣어 발급하는 방식을 제안했습니다.

<details>
<summary><strong>서비스 아키텍처 | 2026년 8월 운영 당시의 EC2와 S3 구성</strong></summary>

![Route 53에서 주소를 조회하고 Nginx를 거쳐 EC2의 Spring Boot로 요청합니다. 일기는 RDS MySQL에 저장하고 사진은 서명 URL로 S3에 직접 올립니다.](assets/architecture/maeum.png)

GitHub Actions에서 SSH로 EC2에 접속한 뒤 서버에서 Gradle로 JAR을 빌드하고 직접 실행했습니다.

</details>

### 문제 해결

1. **기능마다 반복되던 AI 호출과 오류 처리를 통합했습니다.** 일기 답장과 걱정 소각 및 감정 리포트에서 함께 쓰는 [공통 모듈 `AiGateway`](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/15)를 구현했습니다. OpenAI 호출부터 응답 파싱과 오류별 재시도까지 한곳에서 처리합니다. 팀원도 [홈 요약 기능](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/41)에 이 모듈을 사용했습니다.
2. **일기를 수정한 뒤에는 이전 내용에 대한 답장을 걸러냅니다.** [저장 후 비동기로 분석](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/7)하고 [입력 버전과 작업 상태](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/21)가 일치할 때만 결과를 반영합니다. 응답 순서를 바꾼 모의 시험에서 이전 버전의 결과 **300건을 모두 차단**했습니다.
3. **부적을 발급할 때 AI 응답을 기다릴 필요가 없습니다.** [미리 만든 도안 13종](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/issues/29) 중 소각 분석에서 선택한 도안과 네 글자 문구를 DB에 저장했습니다. [저장한 결과를 재사용](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/37)해 모의 저장소에서 부적 52건을 발급하는 동안 추가 AI 호출은 **0회**였습니다.

## [드레스코드](https://github.com/dress-code-team) | 웨딩드레스 피팅 기록을 비교하는 모바일 웹

**백엔드 개발 및 협업 환경 구축**　2026.12 – 현재 / 개발 중 / [화면과 기술 사례](https://ljh8450.github.io/#folio-11)

**핵심 기여**　피팅 기록 수정과 삭제 API를 구현했습니다. 프론트엔드와 백엔드가 같은 명세를 보며 개발하도록 Git 서브모듈 도입을 제안했습니다. GitHub Actions로 [백엔드](https://github.com/dress-code-team/backend/pull/34)와 [프론트엔드](https://github.com/dress-code-team/frontend/pull/16)의 AI 코드 리뷰를 자동화했습니다.

<details>
<summary><strong>서비스 아키텍처 | CloudFront에서 웹과 API 요청을 나누는 방식</strong></summary>

![CloudFront에서 정적 웹 요청은 비공개 S3로 보냅니다. API 요청은 EC2에서 Docker Compose로 실행하는 Caddy와 Spring Boot로 전달합니다.](assets/architecture/dress.png)

피팅 기록은 RDS MySQL에 저장합니다. 생성 이미지는 EC2의 Docker 볼륨에 보관해 컨테이너를 교체해도 유지됩니다.

</details>

### 문제 해결

1. **두 팀이 같은 명세로 최신 코드를 검토하도록 했습니다.** 요구사항과 화면 설계 및 OpenAPI 명세를 담은 `context` 저장소를 [백엔드](https://github.com/dress-code-team/backend/pull/4)와 [프론트엔드](https://github.com/dress-code-team/frontend/pull/4)에 연결했습니다. AI 검토가 끝난 뒤 [담당자가 최신 커밋에 남긴 승인](https://github.com/dress-code-team/backend/pull/48)만 인정합니다.
2. **피팅 기록을 지워도 다른 기록에서 쓰는 사진은 남겨야 했습니다.** 피팅 삭제와 [파일 정리 요청 저장](https://github.com/dress-code-team/backend/pull/52)을 같은 MySQL 트랜잭션으로 묶었습니다. 배치 작업은 마지막 참조까지 사라진 파일만 지우고 실패한 요청은 다시 처리합니다.
3. **AI가 DB의 유일성 제약을 놓쳐 중복 키를 경고했습니다.** [변경 파일에 없던 Flyway SQL](https://github.com/dress-code-team/backend/issues/39)까지 확인하도록 [리뷰 과정에 SQL 대조를 추가](https://github.com/dress-code-team/backend/pull/40)했습니다. 모의 리뷰에서 근거가 부족한 지적 **5건 모두** 수동 검토로 분류했습니다.

## 경험 및 수상

### 활동과 교육

아주대학교 소프트웨어학과 2027년 2월 졸업 예정 / 정보처리기사 2026년 9월 취득

- **2026.09 – 현재　청년취업사관학교 새싹** / [AI 네이티브 Java 백엔드 과정](https://sesac.seoul.kr/sesac/course/offline/courseDetail.do?crsSn=1211)<br>
  Java와 SQL 기초부터 다시 다지고 있습니다. AI로 반복되는 코드와 테스트 초안을 빠르게 작성한 뒤 요구사항에 맞게 동작하는지 직접 확인합니다. 배운 내용을 오늘, 공유함의 동시 저장 검증과 드레스코드의 AI 코드 리뷰에 적용했습니다.
- **2025.09 – 2026.08　코테이토 COTATO** / 백엔드 12기와 13기<br>
  12기에는 팀 프로젝트와 CS 교육에 참여하고 Spring Boot와 Kotlin 스터디를 진행했습니다. 팀의 결정을 따라가는 데 그친 아쉬움이 남아 직접 설계를 제안해 보고자 13기에 다시 지원했습니다.<br>
  13기에는 해커톤 개발을 이끌고 TypeScript 스터디에 적극적으로 참여했습니다. 마음부적 백엔드 파트장을 맡아 팀원들과 AI 연동 방식의 장단점을 토론하며 기술적인 피드백을 주고받는 데 익숙해졌습니다.
- **2025.03 – 2025.08　WeIT** / 데이터 분석 프로젝트
- **2024.07 – 2024.09　Onso FutuRES College** / 지속가능한 미래 인재 양성 과정
- **2023.09 – 2024.02　Timing4All** / 프리랜서 게임 개발<br>
  임원진과 실무진이 제시한 사업 방향에 맞춰 메타버스 게임의 기능과 개발 범위를 정했습니다. **블록나라의 알로스** 영상 촬영용 맵을 함께 만들었습니다. 서대문형무소역사관과의 협약 이후 전시 내용을 게임에서 직접 체험하는 콘텐츠를 기획했습니다.

### 수상 프로젝트

- **2026.07　MME** / COTATO 해커톤 우수상<br>
  힘들었던 경험을 프로레슬링 리그로 돌아보는 서비스입니다. 에피소드 5개로 [중복 없는 10경기](https://github.com/8th-COKERTHON/server-team6/pull/9)를 편성하고 재접속하면 같은 대진을 이어가도록 구현했습니다. [랭킹](https://github.com/8th-COKERTHON/server-team6/pull/8)은 동점자에게 같은 순위를 부여하고 기록 ID로 표시 순서를 고정했습니다.
- **2026.06　BenePicker** / Tishoo 해커톤 우수상<br>
  주변 매장에서 지금 쓸 수 있는 혜택을 찾는 서비스입니다. [홈](https://github.com/BenePicker/BenePicker/pull/14)에는 가까운 순으로 최대 20건을 보여 주고 [지도](https://github.com/BenePicker/BenePicker/pull/25)에는 매장별 최신 유효 혜택 한 건만 표시하도록 API를 나눴습니다. [매장 / 브랜드 / 혜택 통합 검색](https://github.com/BenePicker/BenePicker/pull/21)과 회원별 최근 검색어 10건 조회도 구현했습니다.
- **2024.08　EcoCycle** / 현대차정몽구재단 프로젝트 우수상<br>
  마감 임박 식품의 폐기 문제를 알아보려고 직접 설문을 진행했습니다. 자영업자에게 연락하고 매장 아르바이트생을 인터뷰했습니다. 조사 결과를 바탕으로 소비자와 매장을 연결하는 플랫폼을 기획하고 프로토타입까지 제작했습니다.
