# Sumin Ha · Research profile

Jekyll로 만든 GitHub Pages용 연구 프로필입니다. 게시 주소는 https://sumin124.github.io/ 입니다.

## 게시

`sumin124/sumin124.github.io` 저장소의 루트에 이 프로젝트의 파일을 넣습니다. GitHub의 **Settings → Pages → Build and deployment**에서 **Deploy from a branch**, **main**, **/ (root)**를 선택합니다. 이후 `main`에 커밋을 올리면 GitHub Pages가 다시 빌드합니다.

## 프로필과 논문 목록

- `_config.yml` → `profile`의 `bio`에 소개를 적습니다. 사진 파일을 저장소에 올리고 `photo`에 `/profile.jpg` 같은 경로, `photo_alt`에 사진 설명을 추가합니다.
- 논문은 `_config.yml`의 `publications`에 추가합니다. `date`는 따옴표로 감싼 ISO 형식(`YYYY-MM-DD` 또는 `YYYY-MM`)을 사용합니다. 목록은 날짜 기준 최신순으로 표시됩니다.
- Google Scholar와 GitHub 링크는 `_config.yml`에서 관리합니다.

```yaml
publications:
  - title: "논문 제목"
    authors: [Sumin Ha, "공동 저자"]
    equal_contributors: [Sumin Ha, "공동 저자"] # 공동 기여 표기가 있는 경우 추가
    type: journal # journal, conference, report
    label: "저널·학회의 짧은 이름 또는 Tech Report"
    venue: "저널·학회의 전체 이름"
    date: "2026-01-31"
    url: "https://doi.org/실제-DOI"
```

## 블로그 글 추가

`paper-note-template.md`를 복사해 `_posts/YYYY-MM-DD-paper-slug.md`로 저장합니다. `_posts/` 폴더는 첫 글을 발행할 때 만들면 됩니다. 제목, 요약, 원문 링크, 본문을 작성하고 `tags`에 해당하는 주제를 넣으면 최신 글과 해당 주제 페이지에 같이 표시됩니다. 주제에 여러 개가 해당하면 함께 적을 수 있습니다.

- DOT: `dot`
- Single-cell foundation models: `single-cell-foundation-models`
- Perturbation research: `perturbation`

## 로컬 미리보기

Ruby와 Bundler가 설치된 환경에서 실행합니다.

```sh
bundle install
bundle exec jekyll serve
```

브라우저에서 `http://localhost:4000`을 엽니다. 개인 초안은 `_drafts/`에 작성한 뒤 `bundle exec jekyll serve --drafts`로 미리 볼 수 있습니다.
