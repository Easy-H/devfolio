---
title: READTHEM.md
date: 2026-08-01
tags: [팀 프로젝트, 백엔드]
---

# READTHEM.md

> 개발자를 위한 도서 리뷰 플랫폼

## 프로젝트 정보

- 기간: 2026.06 ~ 2026.08
- 팀: allday-project (백엔드 3명)
- 역할: 백엔드
- 기술: Java, Kotlin, Spring Boot, Spring Security, MySQL, Redis, GitHub Actions
- 링크: [서비스](https://readthem.allday-project.xyz) / [Java 초기 개발](https://github.com/prgrms-be-devcourse/NBE10-12-2-ADP) / [Kotlin 마이그레이션 및 추가 기능 개발](https://github.com/prgrms-be-devcourse/NBE10-12-3-ADP)

## 담당 범위와 개선 사례

- 팀 작업 분담 기준 인증 / 인가, GitHub 소셜 로그인, 리뷰 / 찜 API
- MySQL FULLTEXT INDEX 기반 도서 검색 개선과 검색 fallback의 트랜잭션 분리
- 인기 도서 조회 기능의 Redis 미배포 장애 재현과 대응

## 백엔드 구성

```text
Client
  └─ Spring Boot API
       ├─ GitHub OAuth: 소셜 로그인
       ├─ MySQL: 사용자, 도서, 리뷰, 검색 데이터
       ├─ Redis: 조회수 집계와 인기 도서 계산
       └─ 배포 환경에 Redis가 없을 때: DB 조회수 fallback
```

## 검색 성능과 검색 품질

### 문제

`LIKE '%keyword%'` 검색은 데이터가 증가할수록 느려졌지만, 제목 중간의 단어만 기억하는 사용자도 원하는 도서를 찾을 수 있어야 했다.

### 판단과 구현

- 접두어 검색은 일반 인덱스를 활용할 수 있지만 사용자 검색 범위를 제한한다고 판단함
- 별도 검색 엔진은 현재 규모에서 운영 / 학습 비용이 크다고 판단함
- MySQL FULLTEXT INDEX와 ngram 파서를 적용해 부분 검색과 성능 개선을 함께 시도함
- 제목, 저자, 출판사를 검색 대상으로 구성함

### 선택지 비교

| 선택지 | 장점 | 한계와 판단 |
|---|---|---|
| `LIKE 'keyword%'` | 앞에 와일드카드가 없어 일반 인덱스를 활용할 수 있음 | 제목 첫 단어부터 기억해야 함. 제목 중간의 단어를 검색하는 사용자 흐름을 충분히 지원하지 못함 |
| `LIKE '%keyword%'` | 제목 어느 위치의 단어도 찾을 수 있음 | 앞의 와일드카드 때문에 일반 인덱스를 활용하기 어려워 대용량 데이터에서 느려짐 |
| MySQL FULLTEXT INDEX + ngram | MySQL 네이티브 기능으로 부분 검색과 성능 개선을 함께 기대할 수 있음 | ngram과 stopword 조합에 따른 검색 결과 누락을 별도로 검증해야 함 |
| Groonga 등 별도 검색 기술 | 더 다양한 검색 기능으로 확장 가능 | 현재 요구사항은 MySQL 네이티브 기능만으로 충족 가능. 운영 / 학습 / 연동 비용이 커 현 단계에서는 과도한 설계로 판단 |

### 검색 쿼리

```sql
SELECT b.*
FROM book b
WHERE MATCH(b.title, b.authors, b.publisher)
      AGAINST(:keyword IN BOOLEAN MODE)
ORDER BY MATCH(b.title, b.authors, b.publisher)
      AGAINST(:keyword IN BOOLEAN MODE) DESC,
      b.id DESC;
```

### 결과

- 100만 건 도서 정보 기준 검색 시간을 20초에서 400ms 이하로 단축함
- 운영 환경에서 5개 키워드로 같은 검색 API를 반복 요청해 측정함

### 추가로 발견한 문제

- ngram과 기본 stopword의 조합 때문에 `Java`, `a` 등의 검색 결과가 누락되는 현상을 발견함
- 검색 속도뿐 아니라 짧은 검색어와 긴 검색어 사이의 결과 일관성도 품질 기준으로 삼아야 함을 확인함

### 보완할 검증

- 검색어별 측정 횟수와 평균 / 최대 응답 시간
- stopword 설정 변경 전후의 검색 결과 비교
- 실제 실행 계획과 인덱스 사용 여부

## 배포 장애 대응

### 소셜 로그인 실패

- 2차 배포 직후 팀원 3명 중 2명이 GitHub 소셜 로그인 시 오류 페이지로 이동함
- GitHub 로그인 이후 인증 정보를 전달하는 단계에서 실패하는 것으로 범위를 좁히고, Git 이력에서 JWT가 참조하는 권한 enum이 추가된 변경을 확인함
- JWT가 참조하는 사용자 권한 필드가 기존 데이터에서 `null`인 것을 확인함
- 누락 값을 수정해 로그인을 복구함
- 인증 필드 변경 시 기존 데이터 마이그레이션과 기본값을 함께 검토해야 한다는 점을 배움

### Redis 미배포

- 로컬에서는 Docker로 Redis를 실행했지만 배포 환경에는 Redis가 없어 도서 상세 및 메인 페이지가 실패함
- 로컬에서 Redis를 중지해 같은 오류를 재현함
- Redis가 없으면 데이터베이스 조회수를 사용하는 fallback을 추가함
- 외부 인프라의 불가용 상황도 기능 구현 범위에 포함해야 한다는 기준을 세움

## 코드 리뷰 자동화

- 사용하던 Gemini 코드 리뷰 액션은 PR에서 변경된 파일만 참조해, 리팩토링 규칙 문서를 읽지 못했음
- 참조할 문서의 내용을 리뷰 설정 파일 뒤에 덧붙이는 composite action을 만들어 해결함
- PR 본문에 `Review Refactoring`을 적으면 규칙 문서와 아키텍처 문서를 덧붙이도록 구성함
- [Gemini 코드 리뷰가 참조 문서를 읽지 못한 문제](https://easy-h.github.io/troubleshooting/readthem/gemini-review-reference/) / [PR](https://github.com/prgrms-be-devcourse/NBE10-12-3-ADP/pull/29)

## 트러블슈팅 기록

- [MySQL FULLTEXT ngram 검색 누락](https://easy-h.github.io/troubleshooting/readthem/mysql-fulltext-ngram/)
- [fallback 트랜잭션의 UnexpectedRollbackException](https://easy-h.github.io/troubleshooting/readthem/redis-fallback-transaction/)
- [Redis 미배포로 도서 페이지 조회 실패](https://easy-h.github.io/troubleshooting/readthem/redis-missing-deployment/)
- [권한 값 누락으로 소셜 로그인 실패](https://easy-h.github.io/troubleshooting/readthem/social-login-role-null/)

## 시각 자료

![READTHEM 배포 구성도](../../overview/image/readthem-deployment.png)

*배포 구성도.*

![READTHEM 서비스 홈의 도서 검색, 인기 도서와 리뷰](../../overview/image/readthem-home.png)

*3차 프로젝트 발표자료 48쪽의 서비스 홈 화면.*
