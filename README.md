# 우리의 계절 v0.61 — 배포 최적화판

기존 v0.61의 게임 데이터와 원화 바이트를 유지하고, 코드 내 Base64 이미지를 독립 정적 파일로 분리했습니다. 경제 시스템은 추가하지 않았습니다.

## GitHub Pages
ZIP을 압축 해제한 뒤 index.html, game-assets-1.js~14.js, assets 폴더, vercel.json, .nojekyll을 저장소 루트에 함께 배치합니다. ZIP 자체를 업로드하지 마세요. 이미지 폴더 구조를 유지하세요. 파일이 많으므로 GitHub Desktop으로 한꺼번에 커밋하고 Push하는 방법을 권장합니다. Settings → Pages → Deploy from a branch → main → /(root) → Save. 기존 파일과 세이브를 먼저 백업하세요.

## Vercel
GitHub 저장소와 연결, Framework Preset Other, Root Directory는 index.html이 있는 루트, 빌드 명령 없이 정적 배포합니다. 같은 URL에서 새로 배포하는 경우에만 기존 브라우저 저장 데이터에 접근할 수 있습니다. 실제 계정 배포는 별도로 확인해야 합니다.

## 로컬 실행
폴더를 압축 해제한 뒤 해당 폴더에서 `python -m http.server 8000`을 실행하고 http://localhost:8000/ 을 엽니다. file:// 방식은 브라우저의 캔버스 보안 제한으로 권장하지 않습니다.
