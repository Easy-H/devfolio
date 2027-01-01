---
title: notation
header: notation
date: 2026-04-27
tags: [개인 프로젝트, CI/CD]
marp: true
theme: devfolio-overview
size: 16:9
paginate: true
---

<!-- _class: project intro wide lead -->
<!-- _paginate: false -->

# notation

PR에서 바뀐 클래스 구조를 댓글로 요약하는 GitHub Action

<div class="cols">
<div>

<div class="demo-fit"><iframe data-poster="../../img/projects/notation/banner.png" src="https://chess-freak.github.io/notation/?repo=https://github.com/chess-freak/notation.git&amp;exclude=test/fixtures/**" title="notation 실행 화면" loading="lazy" allowfullscreen></iframe></div>

</div>
<div>

notation은 소스 코드를 분석해 클래스 구조와 관계를 보여주는 웹 애플리케이션입니다. 같은 분석 코드를 Node에서도 실행하도록 분리해, PR을 올리면 추가, 삭제, 변경, 이동한 클래스를 알려주는 GitHub Action을 만들었습니다.

- 구성: JavaScript Action(Node 24)과 재사용 워크플로
- 지원 언어: JavaScript, JSX, TypeScript, TSX, Java, Python, C++, C#

### 링크

- [저장소](https://github.com/chess-freak/notation)
- [웹에서 사용해 보기](https://chess-freak.github.io/notation/)
- [Action 사용법](https://github.com/chess-freak/notation/blob/main/docs/GITHUB_ACTION.md)

</div>
</div>

---

## PR 변경 구조를 댓글 또는 Job Summary로 출력

```yaml
jobs:
  structure:
    uses: chess-freak/notation/.github/workflows/structure.yml@main
```

![diagram notation Action의 실행 흐름](../../img/projects/notation/notation-flow.svg)

---

## 설계에서 고려한 점

- **리뷰 흐름:** 대상 브랜치의 최신 커밋이 아니라 갈라진 지점과 비교해, 다른 사람이 올린 변경이 섞이지 않게 했습니다.
- **댓글 관리:** PR마다 댓글 하나를 만들고 이후에는 고칩니다. 누구나 같은 표식을 적을 수 있어 봇이 쓴 댓글만 수정합니다.
- **병합을 막지 않음:** 분석에 실패하면 경고만 남깁니다. 댓글 권한이 없는 fork PR은 Job Summary에 결과를 남깁니다.
- **권한과 동시 실행:** 쓰기 권한은 부르는 저장소가 정하고, 같은 PR의 실행은 하나만 남겨 댓글이 겹치지 않게 했습니다.
- **외부 입력:** 클래스와 파일 이름은 코드 블록으로 감싸 마크다운이나 멘션으로 해석되지 않게 했습니다.
- **버전 일치:** 재사용 워크플로는 자신과 같은 커밋의 코드를 받아 빌드합니다.

---

## 검증

- `action.yml`과 재사용 워크플로의 입력 및 기본값이 어긋나지 않는지 테스트합니다.
- notation 저장소의 PR에서도 같은 워크플로를 실행합니다.
