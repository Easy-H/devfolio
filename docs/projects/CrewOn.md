---
title: CrewOn
date: 2026-09-01
tags: [팀 프로젝트, 백엔드]
marp: true
theme: portfolio
---

<!-- _class: media -->

<video src="../../video/crewon-pr-sync.mp4" controls muted playsinline preload="metadata"></video>

---

## CrewOn

> GitHub 활동을 기반으로 한 팀 매칭 플랫폼

![bg right:42% contain](../../overview/image/crewon-github-app.png)

- 기간: 2026.08 ~ 2026.09 (현재 서비스 미운영)
- 팀: 오락실 (백엔드 5명)
- 기술: Java, Spring Boot, Spring Security, PostgreSQL, Redis, GitHub App, Webhook, SSE, Resend API
- 링크: [GitHub](https://github.com/prgrms-be-devcourse/NBE10-12-final-Arcade)

---

## 담당 기능

- GitHub OAuth 소셜 로그인, Redis 기반 refresh token 관리와 재발급
- Resend API와 Redis를 이용한 비밀번호 재설정 링크 발송, 30분 후 만료
- GitHub App 사용자 인증과 접근 가능한 저장소 조회
- GitHub Webhook 기반 PR 추가 / 변경 자동 반영
- Redis Pub/Sub과 SSE를 통한 알림 전달

---

## GitHub App 기반 PR 동기화

![diagram GitHub App 기반 PR 동기화 흐름](../../img/diagrams/crewon-pr-sync.svg)

초안의 배치 폴링은 다음 주기까지 반영이 늦고, 연동이 늘수록 API 호출이 늘어나 Webhook 방식으로 전환함

---

## PR 동기화에서 처리한 문제

<div class="cols cards">
<div>

### 권한과 토큰 만료

- GitHub App 설정에서 사용자별 접근 권한을 관리함
- 사용자 인증 토큰 만료로 권한 확인이 실패하면 프론트엔드에 상태를 전달함
- 프론트엔드가 권한 인증을 다시 요청하도록 흐름을 구성함

</div>
<div>

### 중복 이벤트 처리

- 같은 PR의 Webhook 이벤트가 반복 도착할 수 있음을 고려함
- 저장소 ID와 PR ID를 복합 유니크 키로 사용해 중복 저장을 방지함

</div>
</div>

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

## SSE 장애 대응

![diagram SSE timeout 이후 HikariCP 활성 연결이 0에서 10까지 늘어난 관측 시점](../../overview/image/crewon-sse-timeline.svg)

### 관측과 판단

- Nginx에서 SSE가 약 60초마다 끊겨 재접속할 때, HikariCP 활성 연결도 약 1개씩 늘어남
- 최대 10개가 모두 사용 중이 되자 일반 API와 SSR 요청도 HTTP 500을 반환함
- 장기 요청과 JPA 자원이 결합된 구조를 주요 위험으로 판단함. 로그만으로 점유 코드 경로까지 확정하지는 못함

---

## SSE 장애에 적용한 조치

- OSIV를 비활성화하고 SSE 구독 과정의 DB 조회를 제거해 장기 연결과 JPA 자원 생명주기를 분리함
- heartbeat와 Nginx의 SSE 읽기 시간 제한을 조정하고, 연결 종료 시 emitter를 정리함

---

## 부하 테스트와 회고

![half 팀 부하 테스트 모니터링 화면](../../overview/image/crewon-monitoring.png)

### 배운 점

- 외부 플랫폼 연동은 권한, 토큰 만료, 이벤트 중복과 변경 시점을 데이터 모델과 함께 설계해야 함
- 장기 연결 기능은 애플리케이션과 인프라의 timeout, 자원 생명주기를 함께 확인해야 함

---

## 트러블슈팅 기록

- [SSE 재접속 중 HikariCP Connection Pool 소진](https://easy-h.github.io/troubleshooting/crewon/sse-hikaricp/)
- [JWT payload 계약 불일치](https://easy-h.github.io/troubleshooting/crewon/jwt-payload/)
- [`@WithUserDetails` 테스트의 인증 정보 누락](https://easy-h.github.io/troubleshooting/crewon/withuserdetails-securityuser/)
