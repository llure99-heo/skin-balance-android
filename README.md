# 피부 밸런스 — 삼성 갤럭시 스토어용 Android APK 패키지

`www/index.html` 하나로 동작하는 **오늘의 피부 밸런스 & 스킨케어 루틴** 웹앱을 Capacitor(6)로 감싸
무료 GitHub Actions에서 디버그·릴리스 APK를 자동 빌드하는 프로젝트입니다.

## 5줄 요약

1. AdMob 광고 단위 ID는 `www/index.html`의 `ADMOB_CONFIG`에서 `bannerAdId`·`interstitialAdId`를 실제 ID로 바꾸고 `testMode`를 `false`로 변경합니다.
2. AdMob 앱 ID는 GitHub 저장소의 **Settings > Secrets and variables > Actions > Variables**에 `ADMOB_APP_ID`를 추가하면 빌드 시 `AndroidManifest.xml`에 자동 반영됩니다.
3. 릴리스 키스토어는 PC에서 `keytool` 명령으로 만든 뒤 `base64 -w 0`으로 인코딩해 Secret `ANDROID_KEYSTORE_BASE64`에 넣습니다.
4. 같은 화면의 Secrets에 `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` 3개를 추가하면 서명된 `app-release.apk`가 만들어집니다.
5. 저장소에 push하거나 **Actions > Build Android APK > Run workflow**를 누르면 `skin-balance-apk-번호` 아티팩트에서 `app-debug.apk`와 릴리스 APK를 내려받을 수 있습니다.

## 폴더 구성

```
.
├─ www/
│  ├─ index.html          # 앱 본체 (진단·루틴·기록·AdMob 브릿지·개인정보처리방침 모달 내장)
│  └─ privacy.html        # 전체 개인정보처리방침 페이지
├─ capacitor.config.json  # appId com.justinheo.skinbalance / appName 피부 밸런스 / webDir www
├─ package.json           # @capacitor/core·cli·android 6.2.4, @capacitor-community/admob 6.2.0
├─ package-lock.json
└─ .github/workflows/build-apk.yml   # Node 20 + JDK 17 + Android SDK 34 → APK 자동 빌드·업로드
```

`android/` 폴더는 저장소에 올리지 않습니다. 워크플로가 실행될 때마다 `npx cap add android`로 새로 만들고,
AdMob 앱 ID·버전·서명 설정을 자동으로 주입한 뒤 Gradle로 빌드합니다.

## AdMob 설정 방법

### 1) 광고 단위 ID (앱 코드)

`www/index.html` 상단 스크립트의 `ADMOB_CONFIG` 한 곳만 고치면 됩니다.

```js
const ADMOB_CONFIG = {
  bannerAdId: 'ca-app-pub-3940256099942544/6300978111',        // ← 배너 광고 단위 ID
  interstitialAdId: 'ca-app-pub-3940256099942544/1033173712',  // ← 전면 광고 단위 ID
  testMode: true,                 // 실제 광고 ID 적용 시 false
  interstitialEverySaves: 3,      // 기록 저장 3회마다 전면 광고 1회 (0이면 끔)
  nonPersonalized: false
};
```

현재 값은 Google이 공식 제공하는 **테스트 ID**입니다. 테스트 ID와 `testMode: true` 상태에서는 실제 수익이 발생하지 않습니다.
출시 전에는 AdMob 콘솔에서 만든 실제 배너·전면 광고 단위 ID로 바꾸고 `testMode: false`로 변경하세요.
(웹 브라우저에서 열면 광고 대신 하단에 오늘의 스킨케어 팁 바가 표시됩니다.)

### 2) AdMob 앱 ID (AndroidManifest 자동 주입)

GitHub 저장소 → **Settings → Secrets and variables → Actions → Variables → New repository variable**

- 이름: `ADMOB_APP_ID`
- 값: AdMob 콘솔의 앱 ID (예: `ca-app-pub-1234567890123456~1234567890`)

설정하지 않으면 빌드는 Google 테스트 앱 ID(`ca-app-pub-3940256099942544~3347511713`)로 진행됩니다.

## 릴리스 키스토어 설정

키스토어는 한 번만 만들고 안전하게 보관하세요. 잃어버리면 같은 앱으로 업데이트를 올릴 수 없습니다.

```bash
# 1) 키스토어 생성 (비밀번호·alias는 원하는 값으로)
keytool -genkeypair -v -keystore skinbalance-release.jks -alias skinbalance \
  -keyalg RSA -keysize 2048 -validity 10000

# 2) base64 문자열로 인코딩 (줄바꿈 없이)
base64 -w 0 skinbalance-release.jks > keystore.b64      # macOS: base64 -i skinbalance-release.jks -o keystore.b64
```

GitHub 저장소 → **Settings → Secrets and variables → Actions → Secrets → New repository secret** 에 4개를 추가합니다.

| Secret 이름 | 값 |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | `keystore.b64` 파일의 내용 전체 |
| `ANDROID_KEYSTORE_PASSWORD` | 키스토어 비밀번호 |
| `ANDROID_KEY_ALIAS` | `keytool`에서 지정한 alias (예: `skinbalance`) |
| `ANDROID_KEY_PASSWORD` | 키 비밀번호 (보통 키스토어 비밀번호와 동일) |

4개를 모두 넣으면 릴리스 빌드가 서명되어 `app-release.apk`가 생성됩니다.
넣지 않으면 서명되지 않은 `app-release-unsigned.apk`와 테스트용 `app-debug.apk`만 생성됩니다.
(서명되지 않은 APK는 갤럭시 스토어 업로드용으로 쓸 수 없습니다.)

## 빌드 실행 및 APK 받기

1. 변경 사항을 `main` 브랜치에 push하거나, 저장소 **Actions → Build Android APK (피부 밸런스) → Run workflow**를 누릅니다.
2. 실행이 끝나면 해당 실행 화면 하단 **Artifacts**에서 `skin-balance-apk-번호` zip을 내려받습니다.
3. zip 안에는 다음 APK가 들어 있습니다.
   - `android/app/build/outputs/apk/debug/app-debug.apk` — 테스트 설치용
   - `android/app/build/outputs/apk/release/app-release.apk` — 서명 설정 시 갤럭시 스토어 업로드용
4. `versionCode`는 GitHub Actions 실행 번호(`github.run_number`)로 자동 증가하고, `versionName`은 `package.json`의 `version`(현재 `1.0.0`)을 따릅니다.

## 개인정보처리방침 페이지

- 앱 하단의 **개인정보처리방침** 링크를 누르면 앱 안 모달이 열리고, 모달의 **전체 개인정보처리방침 보기**를 누르면 `www/privacy.html`로 이동합니다.
- 갤럭시 스토어 등록 화면에 개인정보처리방침 URL을 요구하면, 이 저장소를 GitHub Pages(또는 별도 웹 서버)로 공개해 `privacy.html` 주소를 넣거나, 앱 내 모달로 안내할 수 있습니다.
- 문의처는 스토어 등록 정보에 표시되는 개발자 연락처를 그대로 안내하도록 작성되어 있습니다.

## 갤럭시 스토어 출시 체크리스트

- [ ] Galaxy Store Seller Portal(셀러 계정) 로그인 및 무료 앱 등록
- [ ] AdMob 실제 배너·전면 광고 단위 ID로 `ADMOB_CONFIG` 교체 + `testMode: false`
- [ ] GitHub Variable `ADMOB_APP_ID` 설정
- [ ] 릴리스 키스토어 생성 후 Secrets 4개 등록 → 서명된 `app-release.apk` 다운로드
- [ ] 개인정보처리방침 URL(GitHub Pages 등) 준비 또는 앱 내 모달로 제출
- [ ] 스크린샷·앱 아이콘(512×512)·앱 소개 문구 준비 (현재 런처 아이콘은 Capacitor 기본 아이콘)
- [ ] 실기기에서 사진 선택·분석, 루틴 저장, 광고 표시 확인

## 참고

- 이 패키지는 JDK 17 + Node 20으로 빌드되는 **Capacitor 6** 기준입니다(compileSdk/targetSdk 34).
- 나중에 갤럭시 스토어의 target API 요구 수준이 35 이상으로 올라가면, `package.json`의 Capacitor 패키지를 7 이상으로, 워크플로의 JDK를 21로 올려야 합니다.
- 광고 SDK는 Google Mobile Ads(`play-services-ads` 23.0.0)를 사용합니다. 로그인·결제·계정 기능은 없고, 피부 기록과 사진은 기기 안에만 저장됩니다.
