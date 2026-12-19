# 피부 밸런스 — 삼성 갤럭시 스토어용 Android APK 패키지

`www/index.html` 하나로 동작하는 **오늘의 피부 밸런스 & 스킨케어 루틴** 웹앱을 Capacitor(6)로 감싸
무료 GitHub Actions에서 디버그·릴리스 APK를 자동 빌드하는 프로젝트입니다.

- 앱 이름: **피부 밸런스** (Skin Balance)
- 패키지명(appId): `com.justinheo.skinbalance`
- 버전: `1.0.0`
- 저장소: https://github.com/llure99-heo/skin-balance-android

## 5줄 요약

1. `www/index.html`의 `ADMOB_CONFIG`에 **실제 AdMob 광고 단위 ID**(배너 `skin_balance_banner`·전면 `skin_balance_interstitial`)를 넣고 `testMode: false`로 반영해 두었습니다.
2. AdMob 앱 ID(`ca-app-pub-5278537502646890~2802325409`)는 GitHub 저장소의 **Settings > Secrets and variables > Actions > Variables**의 `ADMOB_APP_ID`로 빌드 시 `AndroidManifest.xml`에 자동 반영됩니다.
3. 릴리스 키스토어는 `keytool`로 만든 뒤 `base64 -w 0`으로 인코딩해 Secret `ANDROID_KEYSTORE_BASE64`에 넣습니다(또는 `python`으로 만든 PKCS12 키스토어도 JDK 17에서 사용 가능).
4. 같은 화면의 Secrets에 `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` 3개를 추가하면 서명된 `app-release.apk`가 만들어집니다.
5. 저장소에 push하거나 **Actions > Build Android APK > Run workflow**를 누르면 `skin-balance-apk-번호` 아티팩트에서 `app-debug.apk`와 릴리스 APK를 내려받을 수 있습니다.

## 폴더 구성

```
.
├─ www/
│  ├─ index.html          # 앱 본체 (진단·루틴·기록·AdMob 브리지·개인정보처리방침 모달 내장)
│  └─ privacy.html        # 전체 개인정보처리방침 페이지 (앱 내 링크용)
├─ assets/
│  ├─ icon-512.png        # 갤럭시 스토어 등록용 512×512 앱 아이콘 (꽉 찬 사각형, 불투명)
│  ├─ feature-1024x500.png # 갤럭시 스토어 등록용 1024×500 피처 그래픽
│  └─ android/            # 빌드 시 android/app/src/main/res/로 복사되는 런처 아이콘·스플래시
│     ├─ mipmap-{mdpi..xxxhdpi}/ic_launcher.png · ic_launcher_round.png · ic_launcher_foreground.png
│     ├─ drawable*/splash.png
│     └─ values/ic_launcher_background.xml   (#3AA38F 적응형 아이콘 배경색)
├─ store-assets/
│  ├─ screenshot-1-hero.png      # 1080×1920 세로 스크린샷 (첫 화면)
│  ├─ screenshot-2-balance.png   # 1080×1920 (부위별 밸런스·얼굴 맵)
│  ├─ screenshot-3-care.png      # 1080×1920 (오늘의 진단·밸런스 게이지·케어)
│  └─ screenshot-4-routine.png   # 1080×1920 (오늘의 스킨케어 루틴)
├─ docs/
│  ├─ index.html          # GitHub Pages 루트 (privacy.html로 이동)
│  └─ privacy.html        # GitHub Pages 공개용 개인정보처리방침 (www/privacy.html과 동일 내용)
├─ capacitor.config.json  # appId com.justinheo.skinbalance / appName 피부 밸런스 / webDir www
├─ package.json           # @capacitor/core·cli·android 6.2.4, @capacitor-community/admob 6.2.0
├─ package-lock.json
├─ BUILD_AND_STORE_GUIDE.md   # 빌드·서명·갤럭시 스토어 등록 가이드
├─ STORE_LISTING.md           # 스토어 등록 폼용 국문/영문 소개·키워드·개인정보처리방침 URL 초안
└─ .github/workflows/build-apk.yml   # Node 20 + JDK 17 + Android SDK 34 → APK 자동 빌드·업로드
```

`android/` 폴더는 저장소에 올리지 않습니다. 워크플로가 실행될 때마다 `npx cap add android`로 새로 만들고,
앱 아이콘·스플래시(`assets/android/`), AdMob 앱 ID, 버전, 서명 설정을 자동으로 주입한 뒤 Gradle로 빌드합니다.

## AdMob 설정 (반영 완료)

### 1) 광고 단위 ID (앱 코드) — `www/index.html`

```js
const ADMOB_CONFIG = {
  bannerAdId: 'ca-app-pub-5278537502646890/3708533765',        // skin_balance_banner (실제 배너)
  interstitialAdId: 'ca-app-pub-5278537502646890/9555436019',  // skin_balance_interstitial (실제 전면)
  testMode: false,                // 실제 광고 ID 적용 완료
  interstitialEverySaves: 3,      // 기록 저장 3회마다 전면 광고 1회 (0이면 끔)
  nonPersonalized: false
};
```

- AdMob 앱 이름: `피부 밸런스`
- AdMob 앱 ID: `ca-app-pub-5278537502646890~2802325409`
- (웹 브라우저에서 열면 광고 대신 하단에 오늘의 스킨케어 팁 바가 표시됩니다.)

### 2) AdMob 앱 ID (AndroidManifest 자동 주입)

GitHub 저장소 → **Settings → Secrets and variables → Actions → Variables**

- 이름: `ADMOB_APP_ID`
- 값: `ca-app-pub-5278537502646890~2802325409`

설정하지 않으면 빌드는 Google 테스트 앱 ID(`ca-app-pub-3940256099942544~3347511713`)로 진행되니 주의하세요.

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
- 문의처: **llure99@naver.com** · 앱 이름: 피부 밸런스 · 패키지명: `com.justinheo.skinbalance`
- 공개 URL(갤럭시 스토어 등록용): GitHub Pages로 `docs/`를 공개하면 `https://llure99-heo.github.io/skin-balance-android/privacy.html` 로 접근할 수 있습니다.

## 갤럭시 스토어 출시 체크리스트

- [x] AdMob 실제 배너·전면 광고 단위 ID로 `ADMOB_CONFIG` 교체 + `testMode: false`
- [x] 512×512 앱 아이콘(`assets/icon-512.png`)·1024×500 피처 그래픽(`assets/feature-1024x500.png`)·Android 런처 아이콘/스플래시(`assets/android/`) 제작
- [x] 갤럭시 스토어용 세로 스크린샷 4장(1080×1920) `store-assets/`에 정리
- [x] 개인정보처리방침 `docs/privacy.html` 준비 (앱 이름·패키지명·문의 이메일 일치)
- [x] GitHub Variable `ADMOB_APP_ID` 설정 (`ca-app-pub-5278537502646890~2802325409`)
- [ ] 릴리스 키스토어 생성 후 Secrets 4개 등록 → 서명된 `app-release.apk` 다운로드 (현재 빌드는 서명되지 않은 `app-release-unsigned.apk`)
- [x] GitHub Pages(`/docs`) 공개 → https://llure99-heo.github.io/skin-balance-android/privacy.html
- [ ] Galaxy Store Seller Portal에서 무료 앱 등록·심사 제출 (문구는 `STORE_LISTING.md` 참고)
- [ ] 실기기에서 사진 선택·분석, 루틴 저장, 광고 표시 확인

## 참고

- 이 패키지는 JDK 17 + Node 20으로 빌드되는 **Capacitor 6** 기준입니다(compileSdk/targetSdk 34).
- 나중에 갤럭시 스토어의 target API 요구 수준이 35 이상으로 올라가면, `package.json`의 Capacitor 패키지를 7 이상으로, 워크플로의 JDK를 21로 올려야 합니다.
- 광고 SDK는 Google Mobile Ads(`play-services-ads` 23.0.0)를 사용합니다. 로그인·결제·계정 기능은 없고, 피부 기록과 사진은 기기 안에만 저장됩니다.
