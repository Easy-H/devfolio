---
title: READTHEM.md
marp: true
theme: devfolio-submit
size: 16:9
paginate: true
lang: ko
---

<!-- _class: project-intro readthem-intro -->

## READTHEM.md **개발자를 위한 도서 리뷰 플랫폼**

![READTHEM 서비스 홈의 도서 검색, 인기 도서와 리뷰](../../img/projects/readthem/readthem-home.png)

<div class="slide-only">

> **팀**　allday-project  
> **개발 기간**　2026.06–2026.08  
> **팀 구성**　백엔드 3명
>
> **담당**  
> 인증/인가, GitHub 소셜 로그인  
> 리뷰 / 찜 API
>
> - ![w:17](../../img/github.svg) **Java 초기 개발**  
>   <https://github.com/prgrms-be-devcourse/NBE10-12-2-ADP>
> - ![w:17](../../img/github.svg) **Kotlin 이전 및 추가 기능 개발**  
>   <https://github.com/prgrms-be-devcourse/NBE10-12-3-ADP>
> - 🔗 **서비스 주소**  
>   <https://readthem.allday-project.xyz>

</div>

<div class="doc-only">
<table>
<tr><th>팀</th><td>allday-project</td></tr>
<tr><th>개발 기간</th><td>2026.06–2026.08</td></tr>
<tr><th>팀 구성</th><td>백엔드 3명</td></tr>
<tr><th>담당</th><td>인증/인가, GitHub 소셜 로그인<br>리뷰 / 찜 API</td></tr>
<tr><th>기술</th><td>Spring Boot / Spring Security / MySQL / Redis / GitHub Actions</td></tr>
<tr><th>Java 초기 개발</th><td><a href="https://github.com/prgrms-be-devcourse/NBE10-12-2-ADP">https://github.com/prgrms-be-devcourse/NBE10-12-2-ADP</a></td></tr>
<tr><th>Kotlin 이전 및<br>추가 기능 개발</th><td><a href="https://github.com/prgrms-be-devcourse/NBE10-12-3-ADP">https://github.com/prgrms-be-devcourse/NBE10-12-3-ADP</a></td></tr>
<tr><th>서비스 주소</th><td><a href="https://readthem.allday-project.xyz">https://readthem.allday-project.xyz</a></td></tr>
</table>
</div>

---

<p class="eyebrow">READTHEM.md</p>

## 전체 텍스트 인덱스로 도서 검색 개선

<div class="slide-only">

<p class="case-metric"><strong>20초 → 400ms 이하</strong><br><span>도서 100만 건 / 운영 환경 / 키워드 5개로 같은 검색 API 반복 요청</span></p>

- 제목 중간의 단어만 기억해도 책을 찾을 수 있어야 했습니다.
- 제목 / 저자 / 출판사에 MySQL FULLTEXT INDEX와 ngram 파서를 적용했습니다.
- 기본 stopword와 토큰화의 조합으로 일부 결과가 누락되어, 응답 속도와 함께 검색 결과 일관성을 검증 항목으로 잡았습니다.

</div>

<!--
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
-->

---

<!-- _class: case-columns -->

<p class="eyebrow">READTHEM.md</p>

## 검색 시간을 줄인 뒤에도 검색 품질을 검증

![w:800 Java 검색어가 ngram으로 쪼개진 뒤 기본 stopword로 제외되는 과정](../../img/projects/readthem/readthem-ngram.svg)

<div class="slide-only">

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

</div>

<!--
기존 LIKE 검색에서 보이던 `Java`가 FULLTEXT에서 0건이었습니다. 대소문자 문제를 의심했으나, 기본 stopword인 `a` 때문에 `ja`, `av`, `va`가 모두 제외됐습니다. 같은 MySQL 세션에서 stopword를 끄고 인덱스를 다시 만든 뒤 `Java` 검색이 정상화되는 것을 확인했습니다.

인덱스 재생성 직후에는 일시적으로 응답이 느렸습니다. 콜드 캐시의 영향을 구분하고, 검색어별 반복 횟수와 평균 / 최대 응답 시간은 후속 검증 항목으로 남겼습니다.
-->

---

<!-- _class: case-columns -->

<p class="eyebrow page-start">READTHEM.md</p>

## 검색 fallback의 트랜잭션 경계 분리

<div class="slide-only">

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

</div>

<!--
H2 테스트 / 로컬 환경에서 MySQL 전용 FULLTEXT 쿼리가 실패했습니다. 예외를 잡아 제목 검색으로 전환하면 조회는 성공했지만, 같은 트랜잭션이 이미 rollback-only라 응답을 반환할 때 실패했습니다.

트랜잭션이 없는 상위 파사드에서 예외를 받도록 바꿨습니다. FULLTEXT 검색 트랜잭션이 종료된 뒤 별도 트랜잭션에서 제목 검색을 실행해 두 경로를 분리했습니다.
-->

---

<!-- _class: case-columns -->

<p class="eyebrow">READTHEM.md</p>

## 배포 장애에서 인증과 인프라 원인 분리

<div class="slide-only">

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

</div>

<!--
### 소셜 로그인 실패

- 배포 후 일부 기존 사용자만 GitHub 로그인에 실패했습니다.
- JWT가 참조하는 사용자 권한 필드가 기존 데이터에서 `null`인 것을 확인했습니다.
- 누락 값을 수정해 로그인을 복구했습니다.
- 인증 필드 변경 시 기존 데이터 마이그레이션과 기본값을 함께 검토해야 한다는 점을 배웠습니다.

### Redis 미배포

- 배포 환경에 Redis가 없어 도서 상세 및 메인 페이지가 실패했습니다.
- 로컬에서 Redis를 중지해 같은 오류를 재현했습니다.
- Redis가 없으면 데이터베이스 조회수를 사용하는 fallback을 추가했습니다.
- 외부 인프라의 불가용 상황도 기능 구현 범위에 포함해야 한다는 기준을 세웠습니다.
-->
