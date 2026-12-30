---
marp: true
theme: backend-portfolio-document
paginate: true
lang: ko
style: |
  section {
    padding: 68px 64px 72px;
    background: #fff;
    color: #232b35;
    font-family: Paperlogy, 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif;
    font-size: 18px;
    line-height: 1.5;
    word-break: keep-all;
  }
  h1, h2, h3, h4 { color: #192b42; line-height: 1.25; }
  h1 { font-size: 34px; margin: 0 0 20px; padding-bottom: 12px; border-bottom: 2px solid #345878; }
  h2 { font-size: 24px; margin: 20px 0 9px; padding-bottom: 6px; border-bottom: 1px solid #d5deea; }
  section > h2:first-child { font-size: 29px; margin-top: 0; }
  h3 { font-size: 19px; margin: 15px 0 6px; }
  section.project-intro > ul:has(> li > a) {
    margin-top: 14px;
    padding: 10px 0 0;
    list-style: none;
    border-top: 1px solid #d5deea;
    font-size: 16px;
    line-height: 1.4;
  }
  section.project-intro > ul:has(> li > a) li + li { margin-top: 6px; }
  h4 { color: #345878; font-size: 17px; margin: 11px 0 4px; }
  p, ul, ol { margin: 7px 0; }
  li + li { margin-top: 3px; }
  a { color: #25578c; overflow-wrap: anywhere; }
  code { font-size: 0.88em; }
  pre { margin: 12px 0; padding: 11px 14px; background: #f1f5fa; border: 0; }
  blockquote { margin: 10px 0 15px; padding: 4px 13px; border-left: 3px solid #345878; background: #edf2f8; color: #192b42; }
  blockquote p { margin: 3px 0; }
  blockquote::before, blockquote::after { content: none; }
  p:has(> img:only-child) { margin: 14px 0 12px; text-align: center; }
  p:has(> img:only-child) img { display: block; margin-inline: auto; max-width: 100%; object-fit: contain; }
  p:has(> img:only-child) + p > em:only-child { display: block; text-align: center; color: #586778; font-size: 14px; }
  img[src$="/github.svg"] { vertical-align: -0.12em; margin-right: 3px; }
  section::after { color: #586778; font-size: 13px; }

---

# 이지헌 웹 백엔드 포트폴리오

> 사용자 요구를 바탕으로 기술을 선택하고, 데이터와 로그로 장애 원인을 좁히는 백엔드 개발자

![w:17](./image/github.svg) GitHub <https://github.com/easy-h>  
![w:17](./image/mail.svg) 이메일 <skysea001010@gmail.com>

## 핵심 역량

- **사용자 흐름에 맞춘 검색:** 제목 중간의 단어로도 책을 찾을 수 있도록 MySQL FULLTEXT와 ngram을 적용했습니다. 속도와 검색 결과 누락을 함께 확인했습니다.
- **실패 경로 분리:** FULLTEXT 실패가 제목 검색까지 롤백시키지 않도록 각각의 트랜잭션을 분리했습니다.
- **장기 연결과 DB 자원 분리:** SSE 재접속 시점과 활성 DB 연결 수를 대조했고, 구독 과정에서 DB 조회를 제거했습니다.

## 대표 프로젝트

### READTHEM.md

allday-project 팀의 개발자 도서 리뷰 플랫폼입니다. 백엔드에서 인증 / 인가와 리뷰 / 찜 API를 분담했고, 검색 개선과 배포 장애를 다뤘습니다. MySQL FULLTEXT INDEX와 ngram을 적용해 100만 건 기준 검색 시간을 20초에서 400ms 이하로 줄였으며, Redis가 없는 배포 환경에서도 서비스가 동작하도록 fallback을 구성했습니다.

### CrewOn

오락실 팀의 GitHub 활동 기반 팀 매칭 플랫폼입니다. GitHub App 권한 인증, Webhook 기반 PR 동기화와 SSE 알림을 구현했습니다. 중복 이벤트와 토큰 만료를 서비스 흐름에 포함했고, SSE 재접속으로 Connection Pool이 소진된 장애를 분석해 장기 연결과 DB 자원의 생명주기를 분리했습니다.

## 기술 스택

- Java, Kotlin, Spring Boot, Spring Security, JPA
- MySQL, PostgreSQL, Redis
- GitHub OAuth, GitHub App, Webhook, SSE, Resend API
- GitHub Actions, Docker

---

<!-- _class: project-intro -->

## READTHEM.md

> 개발자를 위한 도서 리뷰 플랫폼

**팀 allday-project** / 2026.06–2026.08 / 백엔드 3명

![h:280 READTHEM 서비스 홈의 도서 검색, 인기 도서와 리뷰](./image/readthem-home.png)

*3차 프로젝트 발표자료 48쪽의 서비스 홈 화면.*

**담당**　인증 / 인가, GitHub 소셜 로그인, 리뷰 / 찜 API

**기술**　Spring Boot / Spring Security / MySQL / Redis / GitHub Actions

- **서비스** <https://readthem.allday-project.xyz>
- ![w:17](./image/github.svg) **Java 초기 개발**  
  <https://github.com/prgrms-be-devcourse/NBE10-12-2-ADP>
- ![w:17](./image/github.svg) **Kotlin 이전 및 추가 기능 개발**  
  <https://github.com/prgrms-be-devcourse/NBE10-12-3-ADP>

---

## READTHEM.md / 검색 성능과 검색 품질

### 인덱스 선택
`LIKE '%keyword%'` 검색은 데이터가 증가할수록 느려졌지만, 제목 중간의 단어만 기억하는 사용자도 원하는 도서를 찾을 수 있어야 했습니다.

#### 판단과 구현

- 접두어 검색은 일반 인덱스를 활용할 수 있지만 사용자 검색 범위를 제한한다고 판단했습니다.
- 별도 검색 엔진은 현재 규모에서 운영 / 학습 비용이 크다고 판단했습니다.
- MySQL FULLTEXT INDEX와 ngram 파서를 적용해 부분 검색과 성능 개선을 함께 시도했습니다.
- 제목, 저자, 출판사를 검색 대상으로 구성했습니다.

#### 결과

- 100만 건 도서 정보 기준 검색 시간을 20초에서 400ms 이하로 단축했습니다.
- 운영 환경에서 5개 키워드로 같은 검색 API를 반복 요청해 측정했습니다.

### 속도를 개선한 뒤 검색 누락을 확인

![w:620 Java가 두 글자 토큰으로 분리되고 기본 stopword 때문에 누락되는 과정](./image/readthem-ngram.svg)

기존 LIKE 검색에서 보이던 `Java`가 FULLTEXT에서 0건이었습니다. 대소문자 문제를 의심했으나, 기본 stopword인 `a` 때문에 `ja`, `av`, `va`가 모두 제외됐습니다. 같은 MySQL 세션에서 stopword를 끄고 인덱스를 다시 만든 뒤 `Java` 검색이 정상화되는 것을 확인했습니다.

인덱스 재생성 직후에는 일시적으로 응답이 느렸습니다. 콜드 캐시의 영향을 구분하고, 검색어별 반복 횟수와 평균 / 최대 응답 시간은 후속 검증 항목으로 남겼습니다.

---

## READTHEM.md / 장애 상황의 대체 경로

### 검색 fallback의 트랜잭션 경계

H2 테스트 / 로컬 환경에서 MySQL 전용 FULLTEXT 쿼리가 실패했습니다. 예외를 잡아 제목 검색으로 전환하면 조회는 성공했지만, 같은 트랜잭션이 이미 rollback-only라 응답을 반환할 때 실패했습니다.

트랜잭션이 없는 상위 파사드에서 예외를 받도록 바꿨습니다. FULLTEXT 검색 트랜잭션이 종료된 뒤 별도 트랜잭션에서 제목 검색을 실행해 두 경로를 분리했습니다.

### 배포 장애 대응

#### 소셜 로그인 실패

- 배포 후 일부 기존 사용자만 GitHub 로그인에 실패했습니다.
- JWT가 참조하는 사용자 권한 필드가 기존 데이터에서 `null`인 것을 확인했습니다.
- 누락 값을 수정해 로그인을 복구했습니다.
- 인증 필드 변경 시 기존 데이터 마이그레이션과 기본값을 함께 검토해야 한다는 점을 배웠습니다.

#### Redis 미배포

- 배포 환경에 Redis가 없어 도서 상세 및 메인 페이지가 실패했습니다.
- 로컬에서 Redis를 중지해 같은 오류를 재현했습니다.
- Redis가 없으면 데이터베이스 조회수를 사용하는 fallback을 추가했습니다.
- 외부 인프라의 불가용 상황도 기능 구현 범위에 포함해야 한다는 기준을 세웠습니다.

---

<!-- _class: project-intro -->

## CrewOn

> GitHub 활동 기반 팀 매칭 플랫폼

**팀 오락실** / 2026.08–2026.09 / 백엔드 5명

![h:280 CrewOn GitHub 저장소 관리 화면](./image/crewon-github-app.png)

*팀 시연 영상의 GitHub 저장소 관리 화면.*

**담당**　GitHub App 권한 인증 / 저장소 조회, Webhook 기반 PR 동기화, Redis Pub/Sub / SSE 알림

**인증**　GitHub OAuth, Redis 기반 refresh token 관리, Resend API 기반 비밀번호 재설정

**기술**　Java / Spring Boot / Spring Security / PostgreSQL / Redis

**서비스 상태**　현재 미운영

- ![w:17](./image/github.svg) **CrewOn 저장소**  
  <https://github.com/prgrms-be-devcourse/NBE10-12-final-Arcade>

---

## CrewOn / PR 동기화와 인증 경계

> GitHub App 권한 인증 → 저장소 조회 → PR Webhook 수신 → PR 데이터 저장 → 알림 전달

초안의 배치 폴링은 다음 주기까지 PR 변경 반영이 늦고, 연동이 늘수록 GitHub API 호출도 늘어나는 구조였습니다. PR이 바뀌었을 때 이벤트를 바로 받는 Webhook 방식으로 전환했습니다.

#### 권한과 토큰 만료

- GitHub App 설정에서 사용자별 접근 권한을 관리했습니다.
- 사용자 인증 토큰의 만료로 권한 확인이 실패하면 프론트엔드에 상태를 전달했습니다.
- 프론트엔드가 사용자에게 권한 인증을 다시 요청하도록 흐름을 구성했습니다.

#### 중복 이벤트 처리

- 같은 PR의 Webhook 이벤트가 반복 도착할 수 있음을 고려했습니다.
- 저장소 ID와 PR ID를 복합 유니크 키로 사용해 중복 저장을 방지했습니다.

### 개발 설정과 운영 설정 분리

하나의 GitHub App 설정을 공유하면 개발 서버의 콜백이나 Webhook 주소 변경이 운영 인증에 영향을 줄 수 있었습니다. 와일드카드나 별도 라우팅 방식과 비교한 뒤, GitHub App과 OAuth App을 개발 / 운영 환경별로 분리하기로 했습니다.

### JWT 발급 / 파싱 계약

발급 코드는 ID와 권한만 담았지만 인증 필터는 이메일과 이름까지 읽고 있었습니다. 발급 / 파싱에서 공통 payload 타입을 사용하도록 변경하고, 이름과 이메일이 필요할 때는 회원 ID로 조회하도록 분리했습니다. 기존 principal 주입 테스트로는 실제 JWT 필터 경로의 불일치를 확인하기 어려웠습니다.

---

## CrewOn / SSE 재접속 장애 대응

![w:650 SSE timeout 이후 HikariCP 활성 연결이 0에서 10까지 증가한 관측 시점](./image/crewon-sse-timeline.svg)

*장애 기록에서 재구성한 관측 시점. 시각은 KST이며, active는 HikariCP 활성 연결 수입니다.*

### 관측과 판단

- Nginx에서 SSE가 약 60초마다 끊기고 브라우저가 재접속할 때, HikariCP 활성 연결도 약 1개씩 증가했습니다.
- 최대 10개 연결이 모두 사용 중이 되자 일반 API와 SSR 요청도 HTTP 500을 반환했습니다.
- 장기 요청과 JPA 리소스가 결합된 구조를 주요 위험으로 판단했습니다. 로그만으로 연결을 점유한 정확한 코드 경로까지 확정하지는 못했습니다.

### 적용한 조치

- OSIV를 비활성화하고, SSE 구독에서 DB 조회 대신 인증 컨텍스트의 회원 ID를 사용했습니다.
- 20~30초 heartbeat와 Nginx의 SSE 읽기 시간 제한을 함께 조정하고, 연결 완료 / 오류 / 시간 초과 시 emitter를 정리했습니다.
