# 네온 벽돌깨기 (Neon Brick Breaker)

네온 아케이드 스타일의 벽돌깨기 게임을 안드로이드 앱(WebView)으로 감싼 프로젝트입니다.

- 게임 본체: `app/src/main/assets/index.html` (단일 HTML, 외부 CDN 없음)
- 앱: 전체 화면 WebView, 세로 고정, 패키지 `com.jaeyeong.neonbrickbreaker`
- 빌드: GitHub Actions `Build APK` 워크플로우가 `app-debug.apk`를 아티팩트로 올립니다.

## 설치 파일

`release/neon-brick-breaker.apk`

## 조작

- 화면을 좌우로 밀어 패들을 움직입니다.
- 키보드 ← →, Space(일시정지)
- 4개 벽돌을 연속으로 맞힐 때마다 콤보 배수가 오릅니다(최대 x6).
