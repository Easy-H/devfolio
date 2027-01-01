---
title: CrewOn
marp: true
theme: devfolio-submit
size: 16:9
paginate: true
lang: ko
---

<!-- _class: project-intro -->

## CrewOn **GitHub 활동 기반 팀 매칭 플랫폼**

![CrewOn GitHub 저장소 관리 화면](../../img/projects/crewon/crewon-github-app.png)

<div class="slide-only">

> **팀**　오락실  
> **개발 기간**　2026.08–2026.09  
> **팀 구성**　백엔드 5명
>
> **담당**  
> GitHub App 권한 인증과 저장소 조회  
> Webhook 기반 PR 동기화  
> Redis Pub/Sub / SSE 알림
>
> - ![w:17](../../img/github.svg) **CrewOn 저장소**  
>   <https://github.com/prgrms-be-devcourse/NBE10-12-final-Arcade>
> - ⏸︎ **서비스 상태**　현재 미운영

</div>

<div class="doc-only">
<table>
<tr><th>팀</th><td>오락실</td></tr>
<tr><th>개발 기간</th><td>2026.08–2026.09</td></tr>
<tr><th>팀 구성</th><td>백엔드 5명</td></tr>
<tr><th>담당</th><td>GitHub App 권한 인증과 저장소 조회<br>Webhook 기반 PR 동기화<br>Redis Pub/Sub / SSE 알림</td></tr>
<tr><th>기술</th><td>Java / Spring Boot / Spring Security / PostgreSQL / Redis</td></tr>
<tr><th>CrewOn 저장소</th><td><a href="https://github.com/prgrms-be-devcourse/NBE10-12-final-Arcade">https://github.com/prgrms-be-devcourse/NBE10-12-final-Arcade</a></td></tr>
<tr><th>서비스 상태</th><td>현재 미운영</td></tr>
</table>
</div>

---

<p class="eyebrow">CrewOn</p>

## PR 동기화 / 배치 폴링 초안에서 Webhook으로

<div class="slide-only">

초안은 배치 폴링이었습니다. PR 변경이 다음 조회 주기까지 반영되지 않고, 연동이 늘수록 GitHub API 호출도 늘어나는 구조였습니다.

> GitHub App으로 연결한 저장소에서 PR 변경 Webhook을 수신합니다.
> 저장한 PR 변경 사항은 Redis Pub/Sub과 SSE로 알립니다.

- **중복 저장 방지**　저장소 ID와 PR ID를 복합 유니크 키로 사용했습니다.
- **권한 만료 대응**　확인에 실패하면 프론트엔드에 상태를 전달해 사용자 재인증을 요청했습니다.

</div>

<!--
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
-->

---

<!-- _class: case-columns -->

<p class="eyebrow">CrewOn</p>

## JWT 발급과 파싱의 계약 통일

<div class="slide-only">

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

</div>

<!--
발급 코드는 ID와 권한만 담았지만 인증 필터는 이메일과 이름까지 읽고 있었습니다. 발급 / 파싱에서 공통 payload 타입을 사용하도록 변경하고, 이름과 이메일이 필요할 때는 회원 ID로 조회하도록 분리했습니다. 기존 principal 주입 테스트로는 실제 JWT 필터 경로의 불일치를 확인하기 어려웠습니다.
-->

---

<!-- _class: case-columns -->

<p class="eyebrow page-start">CrewOn</p>

## SSE 재접속과 DB 연결 풀 소진

![w:835 SSE 재접속 장애 때 활성 DB 연결이 0개에서 10개까지 늘어난 관측 시점](../../img/projects/crewon/crewon-sse-timeline.svg)

_장애 기록에서 확인한 시각(KST). active는 HikariCP의 활성 DB 연결 수입니다._

<div class="slide-only">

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

</div>

<!--
### 관측과 판단

- Nginx에서 SSE가 약 60초마다 끊기고 브라우저가 재접속할 때, HikariCP 활성 연결도 약 1개씩 증가했습니다.
- 최대 10개 연결이 모두 사용 중이 되자 일반 API와 SSR 요청도 HTTP 500을 반환했습니다.
- 장기 요청과 JPA 리소스가 결합된 구조를 주요 위험으로 판단했습니다. 로그만으로 연결을 점유한 정확한 코드 경로까지 확정하지는 못했습니다.

### 적용한 조치

- OSIV를 비활성화하고, SSE 구독에서 DB 조회 대신 인증 컨텍스트의 회원 ID를 사용했습니다.
- 20~30초 heartbeat와 Nginx의 SSE 읽기 시간 제한을 함께 조정하고, 연결 완료 / 오류 / 시간 초과 시 emitter를 정리했습니다.
-->
