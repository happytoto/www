# Channel Editions

계정별 홈페이지와 소속 채널의 공개 소개 페이지를 제공합니다. 각 소개 페이지는 원래 플랫폼의 공개 프로필로 연결됩니다.

- `public/index.html` — 전체 홈페이지 목록
- `public/<edition>/index.html` — 계정별 홈페이지
- `public/<edition>/<channel>/index.html` — 채널 소개
- `public/<edition>/privacy/index.html` — 해당 홈페이지 개인정보처리방침
- `public/site.css` — 공통 스타일

계정 식별용 로그인 주소, 운영 메모 및 시트 원본은 배포 소스에 포함하지 않습니다. 정적 웹 서버에서 `public/`을 문서 루트로 사용하세요. 로컬 미리보기는 `python -m http.server 8080 --directory public`으로 실행합니다.
