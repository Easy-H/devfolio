---
title: outpost
header: outpost
date: 2026-12-26
tags: [개인 프로젝트, CI/CD]
marp: true
theme: devfolio-overview
size: 16:9
paginate: true
---

<!-- _class: project intro wide lead -->
<!-- _paginate: false -->

# outpost

근거 자료와 판마다 달라진 내용을 확인할 수 있는 문서 사이트를 만드는 재사용 워크플로

<div class="cols">
<div>

<div class="demo-fit"><iframe data-poster="../../img/projects/outpost/banner.png" src="https://chess-freak.github.io/outpost/" title="outpost 문서" loading="lazy" allowfullscreen></iframe></div>

</div>
<div>

문서 저장소에는 Markdown과 짧은 호출 워크플로만 둡니다. 빌드, 판 보관, GitHub Pages 배포와 Release 생성은 outpost가 맡습니다.

### 링크

- [저장소](https://github.com/chess-freak/outpost)
- [사용 설명서](https://chess-freak.github.io/outpost/)

</div>
</div>

---

## 호출할 워크플로와 배포 설정

- `build.yml`: 문서 사이트를 빌드하고, 발행한 판을 보관한 뒤 배포
- `release.yml`: 태그를 올리면 자료 묶음을 붙인 Release 생성
- `deploy: false`: 배포 없이 빌드만 확인하고 결과를 아티팩트로 남김(PR 검증)

---

## 설계에서 고려한 점

- **최소 권한:** 문서의 HTML을 여는 빌드 작업에는 저장소 쓰기 권한을 주지 않습니다. Release 저장은 별도 작업에서 합니다.
- **권한이 없는 저장소:** 쓰기 권한을 먼저 확인해, 없으면 배포는 하되 새 판은 내지 않습니다.
- **인용 주소 보존:** 새 판을 Release에 저장한 뒤 배포합니다. 지난 판을 읽지 못하면 배포를 멈춥니다.
- **버전:** 내보낸 버전은 날짜 태그로 고정하고, 설정과 주소가 호환되는 최신 빌더는 `v2` 태그로 가리킵니다.

---

## 빌드 → 판 보관 → 배포

```yaml
jobs:
  site:
    uses: chess-freak/outpost/.github/workflows/build.yml@v2
```

![diagram outpost의 작업 순서](../../img/projects/outpost/outpost-flow.svg)

---

## 검증

- 문서 저장소가 부르는 워크플로를 이 저장소의 문서로 실제 실행합니다. Release 워크플로는 `dry_run`으로 확인합니다.
- 빌더 테스트는 서버 세 대에 나눠 실행합니다. 3D 정적 그림 테스트를 함께 돌리면 제한 시간을 넘기기 때문입니다.
