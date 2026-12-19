# 피부 밸런스 — 릴리스 APK 빌드 & 갤럭시 스토어 제출 가이드

이 문서는 `skin-balance-android` 저장소를 갤럭시 스토어 심사 제출 직전까지 진행하기 위한 체크리스트입니다.
명령은 모두 저장소 루트(`apps/galaxy-skin-balance/`) 기준입니다.

## 0. 현재 반영된 값

| 항목 | 값 |
| --- | --- |
| 앱 이름 | 피부 밸런스 |
| 패키지명 | `com.justinheo.skinbalance` |
| 버전 | `1.0.0` (versionCode = GitHub Actions run_number) |
| AdMob 앱 ID | `ca-app-pub-5278537502646890~2802325409` |
| 배너 광고 단위 (`skin_balance_banner`) | `ca-app-pub-5278537502646890/3708533765` |
| 전면 광고 단위 (`skin_balance_interstitial`) | `ca-app-pub-5278537502646890/9555436019` |
| 개인정보처리방침 | `www/privacy.html`, `docs/privacy.html` |
| 문의 이메일 | llure99@naver.com |

`www/index.html`의 `ADMOB_CONFIG`에는 위 배너·전면 ID가 이미 들어가 있고 `testMode: false`입니다.
앱 ID는 워크플로가 `AndroidManifest.xml`의 `com.google.android.gms.ads.APPLICATION_ID`에 주입합니다.

## 1. GitHub 저장소 설정 (1회)

저장소: https://github.com/llure99-heo/skin-balance-android

### 1-1) Variable `ADMOB_APP_ID`

**Settings → Secrets and variables → Actions → Variables → New repository variable**

- Name: `ADMOB_APP_ID`
- Value: `ca-app-pub-5278537502646890~2802325409`

이 값이 없으면 빌드는 Google 테스트 앱 ID(`ca-app-pub-3940256099942544~3347511713`)로 빌드됩니다.
빌드 로그의 `AdMob App ID -> ...` 줄로 실제 값이 들어갔는지 확인합니다.

### 1-2) 릴리스 서명 Secrets

**Settings → Secrets and variables → Actions → Secrets → New repository secret**

| Secret | 설명 |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | 릴리스 키스토어 파일을 `base64 -w 0`으로 인코딩한 문자열 |
| `ANDROID_KEYSTORE_PASSWORD` | 키스토어 비밀번호 |
| `ANDROID_KEY_ALIAS` | 키 alias |
| `ANDROID_KEY_PASSWORD` | 키 비밀번호 (보통 키스토어 비밀번호와 동일) |

키스토어 JSON 저장소는 **잃어버리면 같은 패키지로 업데이트할 수 없으므로** 안전한 곳에 백업합니다.

키스토어는 `keytool`이 있는 PC에서 만드는 방법을 권장합니다.

```bash
keytool -genkeypair -v -keystore skinbalance-release.jks -alias skinbalance \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -dname "CN=Jeongbae Heo, O=Justin Heo, C=KR"
base64 -w 0 skinbalance-release.jks > keystore.b64
```

`keytool`이 없는 환경에서는 Python `cryptography`로 PKCS12 키스토어를 만들 수도 있습니다(JDK 17은 PKCS12를 기본으로 읽음).

```python
# pip install cryptography
from cryptography.hazmat.primitives.asymmetric import rsa
from cryptography.hazmat.primitives import serialization, hashes
from cryptography.hazmat.primitives.serialization import pkcs12
from cryptography import x509
from cryptography.x509.oid import NameOID
import datetime

key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
subject = issuer = x509.Name([x509.NameAttribute(NameOID.COMMON_NAME, "Jeongbae Heo")])
cert = (x509.CertificateBuilder().subject_name(subject).issuer_name(issuer)
        .public_key(key.public_key()).serial_number(x509.random_serial_number())
        .not_valid_before(datetime.datetime.utcnow() - datetime.timedelta(days=1))
        .not_valid_after(datetime.datetime.utcnow() + datetime.timedelta(days=10000))
        .sign(key, hashes.SHA256()))
data = pkcs12.serialize_key_and_certificates(
    b"skinbalance", key, cert, None,
    serialization.BestAvailableEncryption(b"<KEYSTORE_PASSWORD>"))
open("skinbalance-release.jks", "wb").write(data)
```

## 2. 릴리스 APK 빌드

1. `main`에 push하거나 **Actions → Build Android APK (피부 밸런스) → Run workflow**.
2. 워크플로 단계:
   - Node 20 · JDK 17 · Android SDK 34 설치
   - `npm ci` → `npx cap add android` (android 폴더가 없으므로 매번 새로 생성)
   - `assets/android/`의 런처 아이콘·스플래시를 `android/app/src/main/res/`로 복사
   - `ADMOB_APP_ID`를 `AndroidManifest.xml`에 주입 (없으면 테스트 ID)
   - `versionCode = run_number`, `versionName = package.json version`
   - `ANDROID_KEYSTORE_BASE64`가 있으면 릴리스 서명 설정, 없으면 unsigned
   - `./gradlew assembleDebug assembleRelease`
   - `skin-balance-apk-{run_number}` 아티팩트 업로드
3. 아티팩트 다운로드:

```bash
gh run list -R llure99-heo/skin-balance-android --limit 5
gh run download <run_id> -R llure99-heo/skin-balance-android -D downloads/skin-balance-apk/latest
```

- 서명된 파일: `release/app-release.apk` → 갤럭시 스토어 업로드용
- 서명 안 된 경우: `release/app-release-unsigned.apk` (업로드 불가, 테스트용)
- `debug/app-debug.apk` → 실기기 테스트 설치용 (디버그 서명)

### 서명 상태 확인 방법

```bash
# keytool/apksigner가 없을 때: APK 안의 META-INF 서명 블록 유무 확인
python3 - <<'PY'
import zipfile
z = zipfile.ZipFile("app-release.apk")
print([n for n in z.namelist() if n.startswith("META-INF/") and (n.endswith(".SF") or n.endswith(".RSA") or n.endswith(".EC"))])
PY
```

`META-INF/*.SF` + `META-INF/*.RSA`(또는 `.EC`)가 있으면 v1 서명이 들어가 있고, `AndroidManifest.xml`에 `versionName`·AdMob 앱 ID가 반영됐는지 UTF-16 문자열로 확인할 수 있습니다.

## 3. 개인정보처리방침 공개 URL

`docs/privacy.html`은 GitHub Pages로 공개하도록 준비되어 있습니다.

1. 저장소 **Settings → Pages** → Build and deployment: **Deploy from a branch** → Branch `main` / folder `/docs` → Save.
2. 1~2분 뒤 `https://llure99-heo.github.io/skin-balance-android/privacy.html` 접속 확인.
3. 갤럭시 스토어 등록 폼의 개인정보처리방침 URL에 위 주소를 넣습니다.
4. `www/privacy.html`의 내용을 고치면 `docs/privacy.html`에도 같은 내용을 복사해 커밋합니다.

## 4. 갤럭시 스토어(Seller Portal) 등록

- [ ] Seller Portal 로그인 → 앱 등록 → **무료 앱** 선택
- [ ] APK 업로드: 서명된 `app-release.apk`
- [ ] 앱 이름: `피부 밸런스` / 영문 `Skin Balance`
- [ ] 카테고리: 뷰티(스킨케어) 또는 건강
- [ ] 앱 아이콘: `assets/icon-512.png` (512×512 PNG)
- [ ] 피처 그래픽: `assets/feature-1024x500.png` (1024×500 PNG)
- [ ] 스크린샷: `store-assets/screenshot-1-hero.png` ~ `screenshot-4-routine.png` (1080×1920)
- [ ] 짧은 소개·상세 설명·키워드: `STORE_LISTING.md` 복사
- [ ] 개인정보처리방침 URL: GitHub Pages 주소
- [ ] 광고 포함: 예 (Google AdMob 배너·전면)
- [ ] 문의 이메일: llure99@naver.com
- [ ] 심사 제출

## 5. 제출 전 실기기 확인 포인트

- 첫 실행 시 하단에 AdMob 배너가 뜨는지 (실제 광고 ID 사용 중이므로 테스트 기기로 등록하지 않으면 실제 광고가 나옴)
- 기록 저장 3회째에 전면 광고가 1회 뜨는지
- 셀카 촬영·앨범 선택 → 부위별 밝기·붉은기 분석이 동작하는지
- 앱을 껐다 켜도 기록·루틴 체크가 유지되는지
- 개인정보처리방침 모달 → 전체 보기 → `privacy.html` 이동이 되는지
- 런처에 물방울+잎 아이콘과 크림색 스플래시가 보이는지
