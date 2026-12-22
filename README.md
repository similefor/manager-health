# manager-health

식단·운동 관리 앱의 정적 웹 배포 및 정책 문서 저장소입니다. 앱 원본 소스코드는 비공개 저장소에서 따로 관리합니다.

## 웹 앱

- https://similefor.github.io/manager-health/

## 정책 문서

- 개인정보 처리방침: https://similefor.github.io/manager-health/privacy-policy.html
- 이용약관: https://similefor.github.io/manager-health/terms-of-service.html

## 구성

| 경로 | 내용 |
| --- | --- |
| `index.html`, `_expo/`, `assets/` | Expo Router 웹 빌드 결과 (`baseUrl: /manager-health`) |
| `privacy-policy.html` | 개인정보 처리방침 |
| `terms-of-service.html` | 이용약관 |
| `manifest.json`, `icon-*.png` | 웹 앱 매니페스트·아이콘 (임시 아이콘: emerald 옵션 1) |
| `.nojekyll` | GitHub Pages에서 `_expo` 폴더를 그대로 게시하기 위해 필요 |

## 아이콘 교체

지금 아이콘은 임시로 `icon_option_1_emerald.png`를 180/192/512px로 줄여 쓴 것입니다.
최종 아이콘을 정하면 같은 파일 이름(`icon-180.png`, `icon-192.png`, `icon-512.png`, `favicon.ico`)으로 바꿔 commit·push하면 됩니다.

## 주의

- `similefor/manager` 등 비공개 원본 소스는 이 저장소에 올리지 않습니다.
- 웹 앱을 다시 빌드할 때는 앱의 `app.json`에 `expo.experiments.baseUrl: "/manager-health"`가 들어 있어야 합니다.
