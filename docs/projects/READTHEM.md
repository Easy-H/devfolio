---
title: READTHEM.md
date: 2026-08-01
tags: [팀 프로젝트, 백엔드]
marp: true
theme: portfolio
---

<!-- _class: dense -->

## READTHEM.md

> 개발자를 위한 도서 리뷰 플랫폼

![half READTHEM 서비스 홈의 도서 검색, 인기 도서와 리뷰](../../overview/image/readthem-home.png)

- 기간: 2026.06 ~ 2026.08
- 팀: allday-project (백엔드 3명)
- 담당: 인증 / 인가, GitHub 소셜 로그인, 리뷰 / 찜 API
- 개선: FULLTEXT 도서 검색, fallback 트랜잭션 분리, Redis 미배포 대응
- 기술: Java, Kotlin, Spring Boot, Spring Security, MySQL, Redis, GitHub Actions
- 링크: [서비스](https://readthem.allday-project.xyz) / [Java 초기 개발](https://github.com/prgrms-be-devcourse/NBE10-12-2-ADP) / [Kotlin 이전 및 추가 개발](https://github.com/prgrms-be-devcourse/NBE10-12-3-ADP)

---

## 백엔드 구성

```text
Client
  └─ Spring Boot API
       ├─ GitHub OAuth: 소셜 로그인
       ├─ MySQL: 사용자, 도서, 리뷰, 검색
       ├─ Redis: 조회수 집계, 인기 도서
       └─ Redis가 없을 때: DB 조회수 fallback
```

![diagram READTHEM 배포 구성도](../../overview/image/readthem-deployment.png)

---

<!-- _class: dense -->

## 검색 방식 선택

`LIKE '%keyword%'` 검색은 데이터가 늘수록 느려졌지만, 제목 중간의 단어만 기억하는 사용자도 책을 찾을 수 있어야 했음

| 선택지 | 판단 |
|---|---|
| `LIKE 'keyword%'` | 일반 인덱스를 쓸 수 있지만 제목 첫 단어부터 기억해야 함 |
| `LIKE '%keyword%'` | 어느 위치든 찾지만 대용량에서 느림 |
| FULLTEXT + ngram | MySQL 기능만으로 부분 검색과 성능 개선 가능. 검색 누락은 따로 검증 필요 |
| 별도 검색 기술(Groonga 등) | 확장성은 있지만 현재 규모에서는 운영 / 학습 / 연동 비용이 큼 |

```sql
SELECT b.*
FROM book b
WHERE MATCH(b.title, b.authors, b.publisher)
      AGAINST(:keyword IN BOOLEAN MODE)
ORDER BY MATCH(b.title, b.authors, b.publisher)
      AGAINST(:keyword IN BOOLEAN MODE) DESC,
      b.id DESC;
```

---

<!-- _class: dense -->

## 검색 결과와 품질

- 100만 건 기준 검색 시간을 **20초에서 400ms 이하**로 단축함
- 운영 환경에서 5개 키워드로 같은 검색 API를 반복 요청해 측정함

### 속도를 개선한 뒤 확인한 검색 누락

![diagram Java가 ngram으로 나뉜 뒤 기본 stopword로 제외되는 과정](../../overview/image/readthem-ngram.svg)

- ngram과 기본 stopword의 조합 때문에 `Java`, `a` 등의 결과가 누락됨
- 속도뿐 아니라 짧은 검색어와 긴 검색어의 결과 일관성도 품질 기준으로 삼음

### 보완할 검증

- 검색어별 측정 횟수와 평균 / 최대 응답 시간
- stopword 설정 변경 전후의 검색 결과 비교
- 실제 실행 계획과 인덱스 사용 여부

---

<!-- _class: dense -->

## 장애 상황의 대체 경로

### 검색 fallback의 트랜잭션 분리

- H2 환경에서 MySQL 전용 FULLTEXT 쿼리가 실패함
- 예외를 잡아 제목 검색으로 전환해도, 같은 트랜잭션이 rollback-only라 응답에 실패함
- 트랜잭션이 없는 파사드에서 예외를 받고, 별도 트랜잭션에서 제목 검색을 실행함

### Redis 미배포

- 배포 환경에 Redis가 없어 도서 상세와 메인 페이지가 실패함
- 로컬에서 Redis를 중지해 같은 오류를 재현함
- Redis가 없으면 DB 조회수를 사용하는 fallback을 추가함

### 소셜 로그인 실패

- 2차 배포 직후 팀원 3명 중 2명이 GitHub 로그인에 실패함
- JWT가 참조하는 권한 필드가 기존 데이터에서 `null`인 것을 확인함
- 누락 값을 채워 복구함. 인증 필드를 바꿀 때는 기존 데이터의 마이그레이션과 기본값을 함께 검토해야 함

---

<!-- _class: dense -->

## 코드 리뷰 자동화

- 사용하던 Gemini 코드 리뷰 액션은 PR에서 변경된 파일만 참조해, 리팩토링 규칙 문서를 읽지 못했음
- 참조할 문서의 내용을 리뷰 설정 파일 뒤에 덧붙이는 composite action을 만들어 해결함
- PR 본문에 `Review Refactoring`을 적으면 규칙 문서와 아키텍처 문서를 덧붙임
- [PR #29](https://github.com/prgrms-be-devcourse/NBE10-12-3-ADP/pull/29)

## 트러블슈팅 기록

- [Gemini 코드 리뷰의 참조 문서 누락](https://easy-h.github.io/troubleshooting/readthem/gemini-review-reference/)
- [MySQL FULLTEXT ngram 검색 누락](https://easy-h.github.io/troubleshooting/readthem/mysql-fulltext-ngram/)
- [fallback 트랜잭션의 UnexpectedRollbackException](https://easy-h.github.io/troubleshooting/readthem/redis-fallback-transaction/)
- [Redis 미배포로 도서 페이지 조회 실패](https://easy-h.github.io/troubleshooting/readthem/redis-missing-deployment/)
- [권한 값 누락으로 소셜 로그인 실패](https://easy-h.github.io/troubleshooting/readthem/social-login-role-null/)
