---
title: underpromotion
header: underpromotion
date: 2026-05-05
tags: [개인 프로젝트, CI/CD]
marp: true
theme: devfolio-overview
size: 16:9
paginate: true
---

<!-- _class: project intro wide lead -->
<!-- _paginate: false -->

# underpromotion

Markdown 저장소를 포트폴리오 사이트로 빌드하고 배포하는 재사용 워크플로

<div class="cols">
<div>

<div class="demo-fit"><iframe data-poster="../../img/projects/underpromotion/banner.png" src="https://chess-freak.github.io/underpromotion/" title="underpromotion 데모" loading="lazy" allowfullscreen></iframe></div>

</div>
<div>

문서 저장소에는 Markdown과 짧은 워크플로만 두고, 빌드와 GitHub Pages 배포는 underpromotion이 맡습니다. 이 사이트와 [게임 클라이언트 포트폴리오](https://easy-h.github.io/portfolio/)가 이 워크플로로 배포됩니다.

### 링크

- [저장소](https://github.com/chess-freak/underpromotion)
- [데모 사이트](https://chess-freak.github.io/underpromotion/)

</div>
</div>

---

## 문서 저장소에서 호출해 사이트 생성

```yaml
jobs:
  site:
    uses: chess-freak/underpromotion/.github/workflows/build.yml@main
```

![diagram underpromotion 워크플로의 실행 흐름](../../img/projects/underpromotion/underpromotion-flow.svg)

---

## 설계에서 고려한 점

- **빌드와 배포 분리:** `deploy: false`를 주면 배포하지 않고 만든 사이트를 아티팩트로 남깁니다.
- **버전 일치:** 워크플로와 같은 커밋의 빌더를 받아 실행합니다. 정식 버전은 `v0` 태그, 아직 태그를 붙이지 않은 기능은 `main`으로 구분합니다.
- **조용히 틀리지 않기:** 잘못 적은 설정이나 겹치는 주소는 빌드를 멈추고, 빠진 문서와 없는 파일은 경고합니다.

---

## 검증 / 빌더 테스트, 아티팩트, 데모 배포

- push와 PR에서 빌더 테스트를 실행합니다.
- 같은 테스트 워크플로에서 `build.yml`을 `deploy: false`로 불러, 문서 저장소가 쓰는 경로를 그대로 확인합니다.
- 데모 사이트도 같은 워크플로로 배포합니다.
