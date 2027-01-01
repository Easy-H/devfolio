# EasyH 백엔드 포트폴리오

백엔드 개발자 이지헌의 포트폴리오입니다. → <https://easy-h.github.io/devfolio/>

이 저장소에는 문서만 있습니다. `main`에 push하면 GitHub Actions가 [underpromotion](https://github.com/chess-freak/underpromotion) 빌더로 사이트를 만들어 배포합니다.

게임 클라이언트 포트폴리오는 [portfolio](https://github.com/Easy-H/portfolio) 저장소에 있습니다.

## 구조

```
configure.yaml        사이트 이름, 이메일, 색
themes/portfolio-overview.css  프로젝트 글의 Marp 테마
themes/portfolio.css  이전 슬라이드 테마
themes/portfolio-submit.css  모아보기 슬라이드의 테마
page.yaml             첫 화면의 구역
docs/
├ 소개.md
├ 기술.md             첫 화면의 기술 스택 배지
├ actions/            GitHub Actions를 만든 프로젝트
└ projects/
  ├ CrewOn.md         글. 파일 이름이 주소가 된다
  └ CrewOn.yaml       썸네일, 카드 문구, 버튼
img/                  그림. 글의 배너, 썸네일, 흐름 그림은 img/projects/글이름/에 모은다
video/                슬라이드의 시연 영상
overview/             전체 요약 포트폴리오와 그림. 글은 사이트에 나오지 않는다
```

## 프로젝트 추가하기

`docs/projects/`나 `docs/actions/`에 `글이름.md`와 `글이름.yaml`을 만듭니다. 글은 16:9 슬라이드 한 벌만 씁니다. 상세 화면은 `banner` 그림을 제목 뒤에 두고, 모든 장을 글로 이어 보여줍니다. `marp: true`, `theme: devfolio-overview`, `size: 16:9`를 적고 `---`로 장을 나눕니다.

- 첫 장: `<!-- _class: project intro lead -->`(웹 데모는 `intro wide`)와 `_paginate: false`. `# 제목`, 한 줄 설명, `<div class="cols">`의 화면과 정보를 한 장에 둡니다.
- 본문 장 위의 프로젝트 이름은 front matter의 `header`에 `title`과 같은 이름을 적으면 붙습니다. 장마다 적지 않습니다.
- 배너 그림은 `글이름.yaml`에 `banner: ../../img/projects/글이름/banner.png`로 적습니다. 첫 장의 `# 제목`은 배너와 겹치므로 글에서 `style.css`가 숨깁니다.
- 배너 그림: 1280×640. 왼쪽은 밝은 바탕색으로 비우고 그림은 오른쪽 가운데에 둡니다. `img/projects/글이름/banner.png`에 저장합니다. 어두운 바탕을 쓰려면 `style.css`의 배너 글자색도 고칩니다.
- 본문 장: `**프로젝트 이름**` 다음에 `## 장 제목`을 적습니다. 머리표는 글로 볼 때 숨습니다.
- 카드 두 개는 `<div class="cols cards">` 안에 `<div>` 두 개를 놓습니다.
- 장에서 넘친 글은 잘립니다. 글이 많은 장은 `<!-- _class: compact -->`를 적습니다.
- 그림 크기는 alt에 `diagram`, `half`, `timeline`을 적어 정합니다.
- 글로 보기에는 Marp 테마가 적용되지 않습니다. 새 배치를 만들면 `style.css`의 `.deck-reading` 규칙도 함께 고칩니다.

자세한 설정은 빌더의 [글 쓰기](https://github.com/chess-freak/underpromotion/blob/main/docs/beta/writing.md) 문서에 있습니다.

## 내 컴퓨터에서 보기

push하기 전에 결과를 확인합니다. Node.js 22 이상과 인터넷 연결이 필요합니다. 저장소 폴더에서 실행합니다.

```bash
npx github:chess-freak/underpromotion preview
```

## 모아보기와 PDF

`/overview/`은 대표 프로젝트를 이어 읽는 제출용 페이지입니다. 메뉴에는 없고 주소로만 엽니다. 오른쪽 아래의 PDF 버튼은 지금 보는 모양(문서 A4 세로 / 슬라이드)을 내려받으며, PDF는 배포할 때 만듭니다.

모아보기의 장은 `docs/submit/`에 표지(`cover.md`)와 프로젝트별 파일로 둡니다. 슬라이드 모양은 `themes/portfolio-submit.css`, 문서 모양은 `style.css`의 `모아보기` 규칙이 정합니다. 프로젝트 내용이 바뀌면 `docs/projects/`의 상세 글과 함께 고칩니다.

- 실을 글과 순서는 `page.yaml`의 `sources`에서 고릅니다.
- 문서에만 넣을 설명은 장에 HTML 주석(발표자 노트)으로 적습니다. 그 설명이 대신하는 슬라이드 글은 `<div class="slide-only">`로 감쌉니다. 주석의 글은 `/overview/`의 문서 화면과 문서 PDF에 그대로 나오므로, 메모는 적지 않습니다.
- 장 머리의 프로젝트 이름은 `<p class="eyebrow">`로 적습니다. 문서에서는 빠집니다.
- 프로젝트 첫 장의 개요는 슬라이드용 인용과 문서용 표(`<div class="doc-only">`)를 따로 적습니다. 팀, 기간, 담당이나 링크가 바뀌면 둘 다 고칩니다.
- 문서에서 새 쪽으로 시작할 장은 `<p class="eyebrow page-start">`로 적습니다.

`list: collection`은 빌더의 아직 출시되지 않은 main 기능입니다. 출시되면 `.github/workflows/site.yml`을 출시 버전의 SHA로 바꿉니다.
