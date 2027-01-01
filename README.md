# 다자츄 — 카카오톡 Android 테마

톡테마 메이커에서 만든 카카오톡 사용자 테마 프로젝트입니다.
패키지명: `com.kakao.talk.theme.dazachu`

## A. 서버 없이 GitHub에서 APK 만들기 (추천)
1. GitHub에서 새 저장소를 만듭니다 (비공개도 가능).
2. 이 폴더의 파일을 **전부** 업로드합니다. 숨김 폴더 `.github`도 꼭 포함하세요.
   (웹에서 업로드할 때 숨김 폴더가 빠지면 Add file > Create new file에서
   `.github/workflows/build-apk.yml` 경로로 직접 만들어 내용을 붙여넣으세요.)
3. 저장소의 **Actions** 탭에서 `Build theme APK`가 끝날 때까지 기다립니다 (3~6분).
4. 완료된 실행을 열고 아래쪽 **Artifacts > theme-apk**를 내려받아 압축을 풀면 APK가 있어요.
5. 휴대폰에 APK를 옮겨 설치 → 카카오톡 > 더보기 > 설정 > 테마에서 적용합니다.

> 디버그 서명 APK라서, 다음에 다시 빌드한 버전을 설치할 때 "앱이 설치되지 않음"이 나오면
> 기존 테마 앱을 삭제한 뒤 설치하세요.

## B. Android Studio로 빌드
1. Android Studio에서 이 폴더를 엽니다 (JDK 21 필요). Gradle 8.10.2는 Android Studio가 내려받아요.
2. Build > Build App Bundle(s) / APK(s) > Build APK(s)
3. 생성된 APK를 휴대폰에 설치합니다.

테마는 설치 시 어떤 권한도 요청하지 않습니다. 권한 요청이 보이면 파일을 다시 확인하세요.
