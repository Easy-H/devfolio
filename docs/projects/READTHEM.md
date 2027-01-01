---
title: READTHEM.md
header: READTHEM.md
date: 2026-08-01
tags: [팀 프로젝트, 백엔드]
marp: true
theme: devfolio-overview
size: 16:9
paginate: true
---

<!-- _class: project intro lead -->
<!-- _paginate: false -->

# READTHEM.md

개발자를 위한 도서 리뷰 플랫폼입니다.

<div class="cols">
<div>

![wide READTHEM 서비스 홈](../../img/projects/readthem/readthem-home.png)

</div>
<div>

## 도서 검색 성능 개선

<p class="case-metric"><strong>20초 → 400ms 이하</strong><br><span>도서 100만 건 / 운영 환경 / 키워드 5개로 같은 검색 API 반복 요청</span></p>

`LIKE '%keyword%'` 검색이 데이터가 늘수록 느려져 MySQL FULLTEXT + ngram으로 바꿨습니다.

- **기간:** 2026.06 ~ 2026.08
- **팀:** allday-project (백엔드 3명)
- **담당:** 인증 / 인가, GitHub 소셜 로그인, 리뷰 / 찜 API
- **개선:** FULLTEXT 도서 검색, fallback 트랜잭션 분리, Redis 미배포 대응
- **기술:** Java, Kotlin, Spring Boot, Spring Security, MySQL, Redis, GitHub Actions
- **링크:** [서비스](https://readthem.allday-project.xyz) / [Java 초기 개발](https://github.com/prgrms-be-devcourse/NBE10-12-2-ADP) / [Kotlin 이전 및 추가 개발](https://github.com/prgrms-be-devcourse/NBE10-12-3-ADP)

</div>
</div>

---

<!-- _class: web-only -->

## 백엔드 구성

<div class="cols">
<div>

![diagram READTHEM 백엔드 구성](../../img/projects/readthem/readthem-backend.svg)

</div>
<div>

![diagram READTHEM 배포 구성도](../../img/projects/readthem/readthem-deployment.png)

</div>
</div>

---

<!-- _class: web-only -->

## 검색 방식 선택

`LIKE '%keyword%'` 검색은 데이터가 늘수록 느려졌지만, 제목 중간의 단어만 기억하는 사용자도 책을 찾을 수 있어야 했음

| 선택지 | 판단 |
|---|---|
| `LIKE 'keyword%'` | 일반 인덱스를 쓸 수 있지만 제목 첫 단어부터 기억해야 함 |
| `LIKE '%keyword%'` | 어느 위치든 찾지만 대용량에서 느림 |
| **FULLTEXT + ngram (선택)** | MySQL 기능만으로 부분 검색과 성능 개선 가능. 검색 누락은 따로 검증 필요 |
| 별도 검색 기술(Groonga 등) | 확장성은 있지만 현재 규모에서는 운영 / 학습 / 연동 비용이 큼 |

---

<!-- _class: compact web-only -->

## 적용한 검색 쿼리와 결과

<div class="cols">
<div>

```sql
SELECT b.*
FROM book b
WHERE MATCH(b.title, b.authors, b.publisher)
      AGAINST(:keyword IN BOOLEAN MODE)
ORDER BY MATCH(b.title, b.authors, b.publisher)
      AGAINST(:keyword IN BOOLEAN MODE) DESC,
      b.id DESC;
```

</div>
<div>

- 100만 건 기준 검색 시간을 **20초에서 400ms 이하**로 단축함
- 운영 환경에서 5개 키워드로 같은 검색 API를 반복 요청해 측정함

### 보완할 검증

- 검색어별 측정 횟수와 평균 / 최대 응답 시간
- stopword 설정 변경 전후의 검색 결과 비교
- 실제 실행 계획과 인덱스 사용 여부

</div>
</div>

---

<!-- _class: compact -->

## 검색 시간을 줄인 뒤에도 검색 품질을 검증

![diagram Java가 ngram으로 나뉜 뒤 기본 stopword로 제외되는 과정](../../img/projects/readthem/readthem-ngram.svg)

<div class="cols cards">
<div>

### 검색 누락

LIKE에서는 나오던 `Java`가 FULLTEXT에서는 0건이었습니다.

두 글자 토큰에 기본 stopword인 `a`가 포함돼 모두 제외됐습니다.

</div>
<div>

### 복구와 확인

같은 MySQL 세션에서 stopword를 끄고 인덱스를 다시 만들었습니다.

재생성 후 `Java` 검색이 정상화됐습니다.

</div>
</div>

---

<!-- _class: compact -->

## 검색 fallback의 트랜잭션 경계 분리

![diagram 검색 fallback의 트랜잭션 분리 전후](../../img/projects/readthem/readthem-fallback.svg)

H2 환경에서 MySQL 전용 FULLTEXT 쿼리가 실패했습니다. 제목을 다시 조회하는 데는 성공했지만 최종 응답은 실패했습니다.

<div class="cols cards">
<div>

### 기존 / 같은 트랜잭션

1. FULLTEXT 검색 실패
2. 같은 트랜잭션에서 제목 검색
3. `rollback-only`로 최종 응답 실패

</div>
<div>

### 변경 후 / 분리된 트랜잭션

1. 실패한 FULLTEXT 트랜잭션 종료
2. 트랜잭션이 없는 파사드에서 예외 처리
3. 별도 트랜잭션에서 제목 검색 실행

</div>
</div>

---

## 배포 장애에서 인증과 인프라 원인 분리

<div class="cols cards">
<div>

### 소셜 로그인 실패

- 2차 배포 직후 팀원 3명 중 2명이 GitHub 로그인에 실패함
- JWT가 참조하는 권한 필드가 기존 데이터에서 `null`인 것을 확인함
- 누락 값을 채워 복구함. 인증 필드를 바꿀 때는 기존 데이터의 마이그레이션과 기본값을 함께 검토해야 함

</div>
<div>

### Redis 미배포

- 배포 환경에 Redis가 없어 도서 상세와 메인 페이지가 실패함
- 로컬에서 Redis를 중지해 같은 오류를 재현함
- Redis가 없으면 DB 조회수를 사용하는 fallback을 추가함

</div>
</div>

---

<!-- _class: web-only -->

## 코드 리뷰 자동화

- 사용하던 Gemini 코드 리뷰 액션은 PR에서 변경된 파일만 참조해, 리팩토링 규칙 문서를 읽지 못했음
- 참조할 문서의 내용을 리뷰 설정 파일 뒤에 덧붙이는 composite action을 만들어 해결함
- PR 본문에 `Review Refactoring`을 적으면 규칙 문서와 아키텍처 문서를 덧붙임
![diagram 리뷰 설정에 참조 문서를 덧붙이는 흐름](../../img/projects/readthem/readthem-review.svg)

- [PR #29](https://github.com/prgrms-be-devcourse/NBE10-12-3-ADP/pull/29)

---

<!-- _class: web-only -->

## 트러블슈팅 기록

- [Gemini 코드 리뷰의 참조 문서 누락](https://easy-h.github.io/troubleshooting/readthem/gemini-review-reference/)
- [MySQL FULLTEXT ngram 검색 누락](https://easy-h.github.io/troubleshooting/readthem/mysql-fulltext-ngram/)
- [fallback 트랜잭션의 UnexpectedRollbackException](https://easy-h.github.io/troubleshooting/readthem/redis-fallback-transaction/)
- [Redis 미배포로 도서 페이지 조회 실패](https://easy-h.github.io/troubleshooting/readthem/redis-missing-deployment/)
- [권한 값 누락으로 소셜 로그인 실패](https://easy-h.github.io/troubleshooting/readthem/social-login-role-null/)
