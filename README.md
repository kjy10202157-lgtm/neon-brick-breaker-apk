# 네온 벽돌깨기 (Neon Brick Breaker)

네온 아케이드에서 출발한 벽돌깨기 게임을 안드로이드 앱(WebView)으로 감싼 프로젝트입니다.

- 게임 본체: `app/src/main/assets/index.html` (단일 HTML, 외부 CDN·이미지·폰트 요청 없음)
- 앱: 전체 화면 WebView, 가로·세로 모두 지원(`android:screenOrientation="sensor"`), 패키지 `com.jaeyeong.neonbrickbreaker`
- 회전해도 WebView가 다시 로드되지 않습니다(`configChanges`에 `orientation|screenSize|screenLayout|keyboardHidden` 포함).
- 빌드: GitHub Actions `Build APK` 워크플로우가 `app-debug.apk`를 아티팩트로 올리고, 같은 APK를 `release/`에 커밋합니다.

## 설치 파일

`release/neon-brick-breaker.apk`

## 플레이

- 세로에서는 화면 위쪽 HUD, 가로로 돌리면 HUD가 왼쪽 사이드바로 옮겨가고 게임판이 넓게 펼쳐집니다.
- 화면을 좌우로 밀어 패들을 움직입니다. 키보드 ← →, Space(일시정지).
- 4개 벽돌을 연속으로 맞힐 때마다 콤보 배수가 오릅니다(최대 x6).

## 테마 5종

HUD의 🎨 버튼으로 언제든 바꿀 수 있고, 고른 테마는 기기에 저장됩니다.

1. 블록 블라스트 — 캔디/주얼 글로시 3D 벽돌과 빈 보드 격자 (기본)
2. 네온 아케이드 — 시안·마젠타 형광 글로우
3. 파스텔 마카롱 — 크림 배경의 보들보들한 파스텔
4. 크리스탈 오션 — 유리 결정 벽돌과 물빛
5. 선셋 레트로 — 노을, 줄무늬 태양, 원근 격자

## 미리보기

`tests/preview.html`은 브라우저에서 크기와 테마를 골라 확인하는 도구입니다.
`tests/preview.html?w=780&h=380&theme=ocean` 처럼 연다. (게임 페이지는 `?theme=` 쿼리도 받습니다.)
