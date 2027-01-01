---
title: CrewOn
header: CrewOn
date: 2026-09-01
tags: [팀 프로젝트, 백엔드]
marp: true
theme: devfolio-overview
size: 16:9
paginate: true
---

<!-- _class: project intro lead -->
<!-- _paginate: false -->

# CrewOn

GitHub 활동을 기반으로 한 팀 매칭 플랫폼입니다.

<div class="cols">
<div>

<video poster="../../img/projects/crewon/video-still.jpg" src="../../video/crewon-pr-sync.mp4" controls muted playsinline preload="metadata"></video>

![CrewOn GitHub 저장소 관리 화면](../../img/projects/crewon/crewon-github-app.png)

</div>
<div>

- **팀:** 오락실 (백엔드 5명)
- **개발 기간:** 2026.08 ~ 2026.09 (현재 서비스 미운영)
- **기술:** Java, Spring Boot, Spring Security, PostgreSQL, Redis, GitHub App, Webhook, SSE, Resend API
- **GitHub:** <https://github.com/prgrms-be-devcourse/NBE10-12-final-Arcade>

### 담당
- GitHub OAuth 소셜 로그인, Redis 기반 refresh token 관리와 재발급
- Resend API와 Redis를 이용한 비밀번호 재설정 링크 발송, 30분 후 만료
- GitHub App 사용자 인증과 접근 가능한 저장소 조회
- GitHub Webhook 기반 PR 추가 / 변경 자동 반영
- Redis Pub/Sub과 SSE를 통한 알림 전달

</div>
</div>

---

<!-- _class: compact -->

## PR 동기화 / 배치 폴링 초안에서 Webhook으로

초안은 배치 폴링이었습니다. PR 변경이 다음 조회 주기까지 반영되지 않고, 연동이 늘수록 GitHub API 호출도 늘어나는 구조였습니다.

GitHub App으로 연결한 저장소에서 PR 변경 Webhook을 수신합니다.
저장한 PR 변경 사항은 Redis Pub/Sub과 SSE로 알립니다.

![diagram GitHub App 기반 PR 동기화 흐름](../../img/projects/crewon/crewon-pr-sync.svg)

- **중복 저장 방지**　저장소 ID와 PR ID를 복합 유니크 키로 사용했습니다.
- **권한 만료 대응**　확인에 실패하면 프론트엔드에 상태를 전달해 사용자 재인증을 요청했습니다.

---

## JWT 발급과 파싱의 계약 통일

<div class="cols cards">
<div>

### 문제 / 발급과 필터의 불일치

발급 코드는 ID와 권한을 담았지만, 인증 필터는 이메일과 이름까지 읽었습니다.

기존 principal 주입 테스트는 실제 JWT 필터를 지나지 않아 이 불일치를 발견하지 못했습니다.

</div>
<div>

### 조치 / 하나의 payload 타입

발급과 파싱에서 ID와 권한을 담는 `AccessTokenPayload`를 공통으로 사용하도록 바꿨습니다.

이름이나 이메일이 필요한 경우에만 회원 ID로 조회하도록 분리했습니다.

</div>
</div>

---

<!-- _class: compact -->

## SSE 재접속과 DB 연결 풀 소진

![timeline SSE 재접속 장애 때 활성 DB 연결이 0개에서 10개까지 늘어난 관측 시점](../../img/projects/crewon/crewon-sse-timeline.svg)

_장애 기록에서 확인한 시각(KST). active는 HikariCP의 활성 DB 연결 수입니다._

<div class="cols cards">
<div>

### 관측한 장애 흐름

SSE가 약 60초마다 끊겼고, 재접속할 때 활성 DB 연결도 약 1개씩 늘었습니다.

풀의 연결 10개가 모두 사용 중이 되자 일반 API와 SSR 요청도 HTTP 500을 반환했습니다.

</div>
<div>

### 장기 연결과 DB 자원 분리

OSIV를 끄고, 구독 시 DB 조회 대신 인증 정보의 회원 ID를 사용했습니다.

20~30초 heartbeat를 적용하고 Nginx의 읽기 제한을 조정했습니다. 연결 종료 시 SSE emitter도 정리했습니다.

</div>
</div>

장기 요청과 JPA 자원이 결합된 구조를 주요 위험으로 판단했습니다. 로그만으로 점유 코드 경로까지 확정하지는 못했습니다.

---

<!-- _class: compact web-only -->

## 부하 테스트와 회고

![half 팀 부하 테스트 모니터링 화면](../../img/projects/crewon/crewon-monitoring.png)

### 배운 점

- 외부 플랫폼 연동은 권한, 토큰 만료, 이벤트 중복과 변경 시점을 데이터 모델과 함께 설계해야 함
- 장기 연결 기능은 애플리케이션과 인프라의 timeout, 자원 생명주기를 함께 확인해야 함

---

<!-- _class: web-only -->

## 트러블슈팅 기록

- [SSE 재접속 중 HikariCP Connection Pool 소진](https://easy-h.github.io/troubleshooting/crewon/sse-hikaricp/)
- [JWT payload 계약 불일치](https://easy-h.github.io/troubleshooting/crewon/jwt-payload/)
- [`@WithUserDetails` 테스트의 인증 정보 누락](https://easy-h.github.io/troubleshooting/crewon/withuserdetails-securityuser/)
