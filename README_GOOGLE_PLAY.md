# 슬라임 헌터: 방치형 RPG — GitHub 클라우드 자동 빌드 가이드

컴퓨터에 Android Studio를 설치하지 않고, 무료 GitHub 서버에서 `.apk`와 `.aab` 파일을 자동으로 만드는 방법입니다.

## 1단계: GitHub에 프로젝트 올리기
1. [GitHub](https://github.com)에 로그인한 뒤 오른쪽 위 `+` → **New repository**를 눌러 새 저장소를 만듭니다. (이름 예: `slime-hunter`)
2. 생성된 화면에서 **uploading an existing file** 링크를 클릭합니다.
3. 압축을 푼 `SlimeHunterAndroid` 폴더 **안의 모든 파일과 폴더**(`.github` 폴더 포함)를 브라우저에 드래그해서 올리고 **Commit changes**를 누릅니다.
   - 주의: `SlimeHunterAndroid` 폴더 자체가 아니라, 그 **안쪽 파일들**(`.github`, `app`, `build.gradle.kts` 등)이 저장소 최상단에 오도록 올려야 합니다.

## 2단계: 빌드된 APK / AAB 내려받기
1. 저장소 상단의 **Actions** 탭을 클릭합니다.
2. `Build Android APK & AAB` 작업이 초록색 체크 표시(약 2~3분 소요)로 바뀌면 클릭합니다.
3. 맨 아래 **Artifacts** 항목에서 다음 두 파일을 바로 내려받을 수 있습니다.
   - `slime-hunter-debug-apk`: 내 스마트폰에 바로 설치해 테스트할 수 있는 파일
   - `slime-hunter-release-aab`: Google Play Console에 올리는 파일 (Play App Signing 사용 시 그대로 업로드하거나, 키스토어로 서명 후 업로드)
