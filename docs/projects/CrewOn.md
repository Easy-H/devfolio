---
title: CrewOn
date: 2026-09-01
tags: [팀 프로젝트, 백엔드]
---

# CrewOn

> GitHub 활동을 기반으로 한 팀 매칭 플랫폼

## 프로젝트 정보

- 기간: 2026.08 ~ 2026.09
- 팀: 오락실 (백엔드 5명)
- 역할: 백엔드
- 기술: Java, Spring Boot, Spring Security, PostgreSQL, Redis, GitHub App, GitHub Webhook, SSE, Resend API
- 상태: 현재 서비스 미운영
- 링크: [GitHub](https://github.com/prgrms-be-devcourse/NBE10-12-final-Arcade)

## 담당 기능

- GitHub OAuth 소셜 로그인
- Redis 기반 refresh token 관리와 재발급
- Resend API와 Redis를 이용한 비밀번호 재설정 링크 발송 및 30분 후 만료 처리
- GitHub App 사용자 인증과 접근 가능한 저장소 조회
- GitHub Webhook 기반 PR 추가 / 변경 자동 반영
- Redis Pub/Sub과 SSE를 통한 알림 전달

## GitHub App 기반 PR 동기화

```text
사용자
  └─ GitHub App 권한 인증
       └─ 접근 가능한 저장소 조회
            └─ PR 생성 / 변경 Webhook 수신
                 └─ 서비스 PR 데이터 저장
                      └─ 알림 이벤트 전달
```

### 권한과 토큰 만료

- GitHub App 설정에서 사용자별 접근 권한을 관리함
- 사용자 인증 토큰의 만료로 권한 확인이 실패하면 프론트엔드에 상태를 전달함
- 프론트엔드가 사용자에게 권한 인증을 다시 요청하도록 흐름을 구성함

### 중복 이벤트 처리

- 같은 PR의 Webhook 이벤트가 반복 도착할 수 있음을 고려함
- 저장소 ID와 PR ID를 복합 유니크 키로 사용해 중복 저장을 방지함

## SSE 장애 대응

- SSE 재접속 과정에서 데이터베이스 연결이 누적되어 HikariCP Connection Pool이 소진되는 장애를 분석함
- OSIV를 비활성화하고 SSE 구독 과정의 DB 조회를 제거해 장기 연결과 JPA 자원 생명주기를 분리함
- heartbeat와 프록시 설정을 함께 검토해 반복 재접속 조건을 줄임

## 배운 점

- 외부 플랫폼 연동은 API 호출뿐 아니라 권한, 토큰 만료, 이벤트 중복과 변경 시점을 데이터 모델과 함께 설계해야 함
- 장기 연결 기능은 애플리케이션 코드와 인프라의 timeout, 자원 생명주기를 함께 확인해야 함

## 트러블슈팅 기록

- [SSE 재접속 중 HikariCP Connection Pool 소진](https://easy-h.github.io/troubleshooting/crewon/sse-hikaricp/)
- [JWT payload 계약 불일치](https://easy-h.github.io/troubleshooting/crewon/jwt-payload/)
- [`@WithUserDetails` 테스트의 인증 정보 누락](https://easy-h.github.io/troubleshooting/crewon/withuserdetails-securityuser/)

## 시각 자료

![CrewOn GitHub 저장소 관리 화면](../../overview/image/crewon-github-app.png)

*팀 시연 영상의 GitHub 저장소 관리 화면.*

![팀 부하 테스트 모니터링 화면](../../overview/image/crewon-monitoring.png)

*팀 부하 테스트 모니터링 화면. Arcade 발표 PDF 31쪽에서 발췌.*
