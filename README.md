# 등하원 출석 앱

학원 등하원 출석 앱(안드로이드)입니다.

- 출석 번호(전화번호 뒷자리 가능)로 등원 · 하원
- 하원할 때 학년·학기별 수학 문제 2개(주관식), 결과는 OX와 낸 답으로 기록
- 관리 화면(비밀번호) · 학생 여러 명 붙여 넣기 · 연락처에서 고르기
- 월별 학생 보고서(인쇄용 파일) · 백업/복원
- 기록은 기기 안에 저장됩니다.

## APK 받기

`main`에 올리면 GitHub Actions가 APK를 자동으로 만듭니다.
오른쪽 **Releases**에서 가장 최신 `attendance-app.apk`를 받아 설치하세요.

## 구조

- `www/index.html` 앱 화면
- `www/problems.json` 초3~중3 단원별 수학 문제 (780문항)
- `capacitor.config.json` 앱 이름 · 아이디
- `.github/workflows/build-apk.yml` APK 자동 빌드
