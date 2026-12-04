# 에이프릴스 홈 (April's Home) 안내 페이지

보령 의평저수지 앞 독채 민박 **에이프릴스 홈**의 원페이지 안내 사이트입니다.
GitHub Pages로 게시되며, 주소는 `https://berrytrip0506.github.io/aprilshome/` 입니다.

- 충남 보령시 청라면 냉풍욕장길 138-12
- 네이버 예약 · 에어비앤비 · 인스타그램(@aprils_home) 연결

## 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 안내 페이지 본문. 사진 11장과 웹폰트가 모두 파일 안에 들어 있어 외부 요청 없이 열립니다(약 1.8MB). |
| `.nojekyll` | GitHub Pages가 Jekyll 처리를 건너뛰게 하는 표시 파일입니다. |

## 수정 방법

문구·요금·주소는 `index.html`에서 바로 고칠 수 있습니다.
사진을 바꾸려면 원본 템플릿으로 다시 만드는 편이 쉽습니다.

1. 템플릿(`work/aprils/template.html`) 수정
2. `python3 work/aprils/build.py` → `python3 work/aprils/final.py`
3. 새로 나온 `work/에이프릴스홈_원페이지_안내.html`을 이 저장소의 `index.html`로 복사
4. 커밋 후 `main` 브랜치에 푸시하면 몇 분 안에 페이지에 반영됩니다.

## 사진 출처

페이지의 사진은 모두 에이프릴스 홈 제공(네이버 플레이스·에어비앤비 업주 등록 사진)입니다.

## 게시(publish) 방식

이 저장소의 실제 페이지는 **`gh-pages` 브랜치**에서 게시됩니다(GitHub Pages → Source: `gh-pages` / `/`).
`main`은 원본 보관용입니다. 내용을 고친 뒤에는 두 브랜치에 같은 `index.html`을 올려야 사이트에 반영됩니다.
