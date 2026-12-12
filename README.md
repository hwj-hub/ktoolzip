# ktoolzip

ktoolzip.com — 설치·회원가입 없이 브라우저에서 바로 쓰는 무료 웹 도구 모음 (195가지)

- 사이트: https://ktoolzip.com/
- 모든 도구는 단일 `index.html`로 동작하며, 파일은 서버로 전송되지 않고 브라우저 안에서만 처리합니다.
- 구조: `/` 홈(도구 목록), `/{도구이름}/` 각 도구, `/about.html` 소개, `/privacy.html` 개인정보처리방침, `/contact.html` 문의
- SEO: `sitemap.xml`, `robots.txt`, 각 페이지 `canonical` = `https://ktoolzip.com/...`

## 배포

GitHub Pages(`main` 브랜치 루트)로 배포합니다. 커스텀 도메인은 `ktoolzip.com`이며, DNS가 연결되면 저장소 설정에서
Pages의 Custom domain에 `ktoolzip.com`을 넣고 "Enforce HTTPS"를 켜면 됩니다. `.nojekyll`이 있어 Jekyll 처리를 건너뜁니다.

## 문의

woongjin.hwang@gmail.com
