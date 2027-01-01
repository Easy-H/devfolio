---
marp: true
theme: default
size: 16:9
paginate: true
lang: ko
style: |
  section {
    align-content: start;
    padding: 65px 72px;
    color: #162942;
    background: #f7f9fc;
    border-top: 7px solid #28645e;
    font-family: Paperlogy, 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif;
    font-size: 25px;
    line-height: 1.45;
    word-break: keep-all;
  }
  h1, h2 { color: #142845; line-height: 1.16; }
  h1 { font-size: 64px; margin: 0 0 24px; }
  h2 { font-size: 42px; margin: 0 0 18px; }
  p, ul { margin: 12px 0; }
  li + li { margin-top: 10px; }
  a { color: #155c55; overflow-wrap: anywhere; }
  a[href^="https://"] { font-size: 18px; }
  img[src$="/github.svg"] { vertical-align: -0.12em; margin-right: 3px; }
  section::after { color: #526783; font-size: 19px; }
  section.cover { align-content: center; background: #14243b; color: #e1edf9; border-color: #74cbbc; }
  section.cover h1 { color: #fff; }
  section.cover h2 { color: #aee2d8; font-size: 32px; }
  section.cover a { color: #abebe0; }
  section.cover img[src$="/github.svg"], section.cover img[src$="/mail.svg"] { filter: brightness(0) invert(1); }
  section > p:first-child strong { color: #28645e; font-size: 19px; }
  blockquote { margin: 18px 0; padding: 10px 17px; border-left: 4px solid #28645e; background: #e6f1ee; color: inherit; }
  blockquote p { margin: 0; }
  blockquote::before, blockquote::after { content: none; }
  p:has(> img:only-child) { margin: 14px 0 10px; text-align: center; }
  p:has(> img:only-child) img { display: block; margin-inline: auto; max-width: 100%; object-fit: contain; }
  p:has(> img:only-child) + p > em:only-child { display: block; text-align: center; font-size: 17px; color: #526783; }
  section.project-intro {
    display: grid;
    grid-template-columns: 550px minmax(0, 1fr);
    column-gap: 38px;
    align-content: center;
    align-items: start;
  }
  section.project-intro > h2 {
    grid-column: 1 / -1;
    display: flex;
    align-items: baseline;
    gap: 22px;
    margin: 0 0 30px;
    font-size: 57px;
  }
  section.project-intro > h2 strong {
    color: #526783;
    font-size: 24px;
    font-weight: 500;
    letter-spacing: -0.025em;
  }
  section.project-intro > p:has(> img) {
    grid-area: 2 / 1;
    margin: 0;
    text-align: start;
  }
  section.project-intro > p:has(> img) img {
    display: block;
    margin: 0;
    max-width: 100%;
    max-height: 395px;
    border-radius: 8px;
    object-fit: contain;
    object-position: left center;
  }
  section.readthem-intro {
    align-content: center;
    padding-top: 44px;
    padding-bottom: 44px;
  }
  section.readthem-intro > p:has(> img) img {
    max-height: 392px;
    border-radius: 8px;
  }
  section.project-intro > blockquote {
    grid-area: 2 / 2;
    min-width: 0;
    margin: 0;
    padding: 0;
    border: 0;
    background: transparent;
    font-size: 21px;
  }
  section.project-intro > blockquote p { margin: 0 0 13px; }
  section.project-intro > blockquote strong { color: #28645e; }
  section.project-intro > blockquote ul {
    margin: 4px 0 0;
    padding: 11px 0 0;
    list-style: none;
    border-top: 1px solid #cedae6;
    font-size: 17px;
    line-height: 1.35;
  }
  section.project-intro li + li { margin-top: 5px; }
  section.project-intro li a { font-size: 16px; }
  section.case-columns {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 13px 24px;
    align-content: start;
  }
  section.case-columns > :is(h2, p) { grid-column: 1 / -1; margin: 0; }
  section.case-columns > p:has(> img) { margin: 4px 0; }
  section.case-columns > blockquote {
    min-width: 0;
    margin: 0;
    padding: 17px 19px 20px;
    border: 1px solid #d8e1ec;
    border-top: 4px solid #28645e;
    background: #fff;
    font-size: 23px;
  }
  section.case-columns > blockquote h3 {
    margin: 0 0 9px;
    color: #28645e;
    font-size: 26px;
  }
  section.case-columns > blockquote p + p { margin-top: 12px; }
  section.case-columns > blockquote ol { margin: 0; padding-left: 28px; }
  section.case-columns > blockquote ol li + li { margin-top: 8px; }
  table { display: table; width: 100%; font-size: 23px; background: white; }
  th { background: #e5edf8; color: #142845; text-align: left; }
  th, td { padding: 9px 12px; vertical-align: top; }
  .case-metric { border-left: 4px solid light-dark(#28645e, #76d3ad); padding: 10px 16px; background: light-dark(#e6f1ee, #1d3430); }
  .case-metric strong { display: inline-block; font-size: 1.85em; line-height: 1.15; }
  .case-metric span { font-size: 0.83em; }
---

<!-- _class: cover -->
<!-- _paginate: false -->

# 웹 백엔드 포트폴리오

## 이지헌

외부 서비스 연동과 운영 장애 분석 경험을 갖춘 백엔드 개발자

![w:17](./image/github.svg) GitHub <https://github.com/easy-h>  
![w:17](./image/mail.svg) 이메일 <skysea001010@gmail.com>

---

## 대표 프로젝트와 기술

| 프로젝트                | 맡은 작업                                    |
| ----------------------- | -------------------------------------------- |
| [READTHEM.md / 3장](#3) | 인증 / 인가, 리뷰 / 찜 API, 도서 검색 개선       |
| [CrewOn / 8장](#8)      | GitHub App 권한 인증, PR 동기화, 실시간 알림 |

- **애플리케이션**　Java / Kotlin / Spring Boot / Spring Security / JPA
- **데이터**　MySQL / PostgreSQL / Redis
- **연동 / 배포**　GitHub App / Webhook / SSE / Resend API / GitHub Actions / Docker

---

<!-- _class: project-intro readthem-intro -->

## READTHEM.md **개발자를 위한 도서 리뷰 플랫폼**

![READTHEM 서비스 홈의 도서 검색, 인기 도서와 리뷰](../img/projects/readthem/readthem-home.png)

> **팀**　allday-project  
> **개발 기간**　2026.06–2026.08  
> **팀 구성**　백엔드 3명
>
> **담당**  
> 인증/인가, GitHub 소셜 로그인  
> 리뷰 / 찜 API
>
> - ![w:17](./image/github.svg) **Java 초기 개발**  
>   <https://github.com/prgrms-be-devcourse/NBE10-12-2-ADP>
> - ![w:17](./image/github.svg) **Kotlin 이전 및 추가 기능 개발**  
>   <https://github.com/prgrms-be-devcourse/NBE10-12-3-ADP>
> - 🔗 **서비스 주소**  
>   <https://readthem.allday-project.xyz>

---

**READTHEM.md**

## 전체 텍스트 인덱스로 도서 검색 개선

<p class="case-metric"><strong>20초 → 400ms 이하</strong><br><span>도서 100만 건 / 운영 환경 / 키워드 5개로 같은 검색 API 반복 요청</span></p>

- 제목 중간의 단어만 기억해도 책을 찾을 수 있어야 했습니다.
- 제목 / 저자 / 출판사에 MySQL FULLTEXT INDEX와 ngram 파서를 적용했습니다.
- 기본 stopword와 토큰화의 조합으로 일부 결과가 누락되어, 응답 속도와 함께 검색 결과 일관성을 검증 항목으로 잡았습니다.

---

<!-- _class: case-columns -->

**READTHEM.md**

## 검색 시간을 줄인 뒤에도 검색 품질을 검증

![w:800 Java 검색어가 ngram으로 쪼개진 뒤 기본 stopword로 제외되는 과정](../img/projects/readthem/readthem-ngram.svg)

> ### 검색 누락
>
> LIKE에서는 나오던 `Java`가 FULLTEXT에서는 0건이었습니다.
>
> 두 글자 토큰에 기본 stopword인 `a`가 포함돼 모두 제외됐습니다.

> ### 복구와 확인
>
> 같은 MySQL 세션에서 stopword를 끄고 인덱스를 다시 만들었습니다.
>
> 재생성 후 `Java` 검색이 정상화됐습니다.

---

<!-- _class: case-columns -->

**READTHEM.md**

## 검색 fallback의 트랜잭션 경계 분리

H2에서 MySQL 전용 검색 쿼리가 실패했습니다.
제목을 다시 조회하는 데는 성공했지만, 최종 응답은 실패했습니다.

> ### 기존 / 같은 트랜잭션
>
> 1. FULLTEXT 검색 실패
> 2. 같은 트랜잭션에서 제목 검색
> 3. `rollback-only`로 최종 응답 실패

> ### 변경 후 / 분리된 트랜잭션
>
> 1. 실패한 FULLTEXT 트랜잭션 종료
> 2. 트랜잭션이 없는 파사드에서 예외 처리
> 3. 별도 트랜잭션에서 제목 검색 실행

---

<!-- _class: case-columns -->

**READTHEM.md**

## 배포 장애에서 인증과 인프라 원인 분리

> ### GitHub 로그인 실패
>
> **관측**
> 배포 직후 일부 기존 사용자만 로그인에 실패했습니다.
>
> **조치**
> JWT가 참조하는 권한 필드의 누락 값을 채웠습니다.

> ### 도서 상세와 메인 페이지 오류
>
> **재현**
> 로컬 Redis를 중지해 배포 환경과 같은 오류를 확인했습니다.
>
> **조치**
> Redis가 없을 때 DB에 저장된 조회수를 사용하도록 바꿨습니다.

---

<!-- _class: project-intro -->

## CrewOn **GitHub 활동 기반 팀 매칭 플랫폼**

![CrewOn GitHub 저장소 관리 화면](../img/projects/crewon/crewon-github-app.png)

> **팀**　오락실  
> **개발 기간**　2026.08–2026.09  
> **팀 구성**　백엔드 5명
>
> **담당**  
> GitHub App 권한 인증과 저장소 조회  
> Webhook 기반 PR 동기화  
> Redis Pub/Sub / SSE 알림
>
> - ![w:17](./image/github.svg) **CrewOn 저장소**  
>   <https://github.com/prgrms-be-devcourse/NBE10-12-final-Arcade>
> - ⏸︎ **서비스 상태**　현재 미운영

---

**CrewOn**

## PR 동기화 / 배치 폴링 초안에서 Webhook으로

초안은 배치 폴링이었습니다. PR 변경이 다음 조회 주기까지 반영되지 않고, 연동이 늘수록 GitHub API 호출도 늘어나는 구조였습니다.

> GitHub App으로 연결한 저장소에서 PR 변경 Webhook을 수신합니다.
> 저장한 PR 변경 사항은 Redis Pub/Sub과 SSE로 알립니다.

- **중복 저장 방지**　저장소 ID와 PR ID를 복합 유니크 키로 사용했습니다.
- **권한 만료 대응**　확인에 실패하면 프론트엔드에 상태를 전달해 사용자 재인증을 요청했습니다.

---

<!-- _class: case-columns -->

**CrewOn**

## JWT 발급과 파싱의 계약 통일

> ### 문제 / 발급과 필터의 불일치
>
> 발급 코드는 ID와 권한을 담았지만, 인증 필터는 이메일과 이름까지 읽었습니다.
>
> 기존 principal 주입 테스트는 실제 JWT 필터를 지나지 않아 이 불일치를 발견하지 못했습니다.

> ### 조치 / 하나의 payload 타입
>
> 발급과 파싱에서 ID와 권한을 담는 `AccessTokenPayload`를 공통으로 사용하도록 바꿨습니다.
>
> 이름이나 이메일이 필요한 경우에만 회원 ID로 조회하도록 분리했습니다.

---

<!-- _class: case-columns -->

**CrewOn**

## SSE 재접속과 DB 연결 풀 소진

![w:835 SSE 재접속 장애 때 활성 DB 연결이 0개에서 10개까지 늘어난 관측 시점](../img/projects/crewon/crewon-sse-timeline.svg)

_장애 기록에서 확인한 시각(KST). active는 HikariCP의 활성 DB 연결 수입니다._

> ### 관측한 장애 흐름
>
> SSE가 약 60초마다 끊겼고, 재접속할 때 활성 DB 연결도 약 1개씩 늘었습니다.
>
> 풀의 연결 10개가 모두 사용 중이 되자 일반 API와 SSR 요청도 HTTP 500을 반환했습니다.

> ### 장기 연결과 DB 자원 분리
>
> OSIV를 끄고, 구독 시 DB 조회 대신 인증 정보의 회원 ID를 사용했습니다.
>
> 20~30초 heartbeat를 적용하고 Nginx의 읽기 제한을 조정했습니다. 연결 종료 시 SSE emitter도 정리했습니다.
