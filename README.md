# EasyH 백엔드 포트폴리오

백엔드 개발자 이지헌의 포트폴리오입니다. → <https://easy-h.github.io/devfolio/>

이 저장소에는 문서만 있습니다. `main`에 push하면 GitHub Actions가 [underpromotion](https://github.com/chess-freak/underpromotion) 빌더로 사이트를 만들어 배포합니다.

게임 클라이언트 포트폴리오는 [portfolio](https://github.com/Easy-H/portfolio) 저장소에 있습니다.

## 구조

```
configure.yaml        사이트 이름, 이메일, 색
themes/portfolio.css  슬라이드의 Marp 테마
page.yaml             첫 화면의 구역
docs/
├ 소개.md
├ actions/            GitHub Actions를 만든 프로젝트
└ projects/
  ├ CrewOn.md         글. 파일 이름이 주소가 된다
  └ CrewOn.yaml       썸네일, 카드 문구, 버튼
img/                  아이콘, 썸네일, 흐름 그림
video/                슬라이드의 시연 영상
overview/             전체 요약 포트폴리오와 그림. 글은 사이트에 나오지 않는다
```

## 프로젝트 추가하기

`docs/projects/`나 `docs/actions/`에 이름이 같은 `.md`와 `.yaml`을 만듭니다. 글은 세로 슬라이드로 보여줍니다. 글 맨 위에 `marp: true`와 `theme: portfolio`를 적고 `---`로 장을 나눕니다. yaml에는 `view: slide`와 `source`를 적습니다.

- 세로(`tall`) 장은 두 장씩 나란히 보이므로 짝수로 맞춥니다.
- 장에서 넘친 글은 잘립니다. 글이 많은 장은 맨 위에 `<!-- _class: dense -->`를 적습니다.
- 그림 크기는 alt에 `diagram`, `half`, `wide`를 적어 정합니다.

자세한 설정은 빌더의 [글 쓰기](https://github.com/chess-freak/underpromotion/blob/main/docs/beta/writing.md) 문서에 있습니다.

## 내 컴퓨터에서 보기

push하기 전에 결과를 확인합니다. Node.js 22 이상과 인터넷 연결이 필요합니다. 저장소 폴더에서 실행합니다.

```bash
npx github:chess-freak/underpromotion preview
```
