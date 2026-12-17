# 내 시간표

NEIS 교육정보 개방 포털에서 우리 반 시간표와 급식을 가져와 보여주는 웹페이지예요.

## 저장소에 올릴 파일 (모두 맨 위 폴더에 그대로)
`index.html`, `manifest.webmanifest`, `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `README.md`, `pages.yml`

## 꼭 해야 하는 설정
1. **pages.yml 옮기기**: 저장소에서 `pages.yml`을 열고 연필(✏️) 버튼을 눌러요. 파일 이름 칸 맨 앞에 `.github/workflows/` 를 붙여 `.github/workflows/pages.yml` 로 바꾼 뒤 Commit해요.
2. **인증키 등록**: Settings → Secrets and variables → Actions → New repository secret → Name `NEIS_KEY`, Secret에 NEIS 인증키.
3. **Pages 설정**: Settings → Pages → Source를 **GitHub Actions**로 바꿔요.
4. **Actions** 탭에서 배포(초록색 체크)가 끝나면 `https://<아이디>.github.io/<저장소>/` 로 열려요.

인증키를 `index.html`에 직접 적지 마세요. `__NEIS_KEY__` 자리는 배포할 때 자동으로 채워져요.
