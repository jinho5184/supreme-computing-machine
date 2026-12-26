# 피싱크루 예약관리 Android APK 빌드 패키지 (v1.0)

GitHub에 그대로 올리면 **GitHub Actions**가 자동으로 안드로이드 설치 파일(`.apk`)을 만들어 줍니다.

## 1. GitHub 업로드 및 APK 빌드 순서 (PC 권장)
1. 이 압축 파일(`FishingCrewApp_v1.0.zip`)의 압축을 풉니다.
2. GitHub 웹 사이트에서 새 저장소(New Repository)를 하나 만듭니다. (예: `fishing-crew-app`, Private/Public 모두 가능)
3. 저장소 화면에서 **uploading an existing file**을 누르고, 압축을 푼 폴더 안의 파일과 폴더(`.github`, `app`, `build.gradle`, `settings.gradle`, `gradle.properties`, `README.md`)를 모두 드래그해 올린 뒤 **Commit changes**를 누릅니다.
4. 상단 **Actions** 탭으로 들어가면 `Build FishingCrew Android APK` 작업이 자동으로 실행됩니다. (약 2~3분 소요)
5. 초록색 체크(완료)가 뜨면 해당 항목을 클릭하고, 하단 **Artifacts**에서 `FishingCrew_v1.0_APK`를 눌러 다운로드합니다.
6. 다운받은 압축 안의 `FishingCrew_v1.0.apk`를 스마트폰으로 옮겨 설치합니다.

## 2. 포함된 개선 사항
- **영구 로컬 저장 (이중 안전)**: 안드로이드 앱 내부 파일(`fishing_crew_data.json`)과 `localStorage`에 동시 저장되어 앱을 껐다 켜도 초기화되지 않습니다.
- **오프라인 100% 작동**: 외부 인터넷 라이브러리 없이 바다 위 통신이 약한 곳에서도 즉시 열립니다.
- **안드로이드 네이티브 기능 연동**: 카톡 공지 원클릭 복사·바로 공유, 백업 JSON 공유 및 파일 복원, 뒤로가기 버튼 오작동 방지(2회 터치 종료).
