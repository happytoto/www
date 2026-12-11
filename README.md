# Channel Editions

계정별 홈페이지와 소속 채널의 공개 소개 페이지를 제공합니다. 각 소개 페이지는 원래 플랫폼의 공개 프로필로 연결됩니다.

- `public/index.html` — 전체 홈페이지 목록
- `public/<edition>/index.html` — 계정별 홈페이지
- `public/<edition>/<channel>/index.html` — 채널 소개
- `public/<edition>/privacy/index.html` — 해당 홈페이지 개인정보처리방침
- `public/site.css` — 공통 스타일

계정 식별용 로그인 주소, 운영 메모 및 시트 원본은 배포 소스에 포함하지 않습니다. 정적 웹 서버에서 `public/`을 문서 루트로 사용하세요. 로컬 미리보기는 `python -m http.server 8080 --directory public`으로 실행합니다.

## YouTube 업로드 관리

- `/upload/`: Channel Editions 업로드 관리 서비스 홈. 채널 운영자가 OAuth 동의 화면에서 확인할 수 있는 공개 설명입니다.
- `/<edition>/upload/`: YouTube 채널이 있는 7개 계정의 업로드 안내와 해당 채널 목록입니다.
- `/upload/privacy/`와 `/upload/terms/`: 같은 서비스의 Google 데이터 처리방침 및 이용약관입니다. 기존 `/<edition>/privacy/`는 공개 채널 소개 사이트 방문자에 대한 방침입니다.
- 업로드와 Google 동의는 운영자 환경에서 진행합니다. 이 사이트는 정적 안내 페이지입니다.
