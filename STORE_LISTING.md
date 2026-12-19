# 갤럭시 스토어 앱 등록 폼 입력용 문구 (피부 밸런스)

> 그대로 복사해 갤럭시 스토어 Seller Portal 등록 폼에 넣을 수 있도록 정리한 초안입니다.

## 기본 정보

| 항목 | 값 |
| --- | --- |
| 앱 이름 (국문) | 피부 밸런스 |
| 앱 이름 (영문) | Skin Balance |
| 패키지명 | `com.justinheo.skinbalance` |
| 버전 | 1.0.0 (versionCode는 Actions 실행 번호) |
| 가격 | 무료 (광고 포함) |
| 카테고리 | 건강/뷰티(스킨케어) — Seller Portal 카테고리에서 `뷰티` 또는 `건강/피트니스` 중 선택 |
| 앱 아이콘 | `assets/icon-512.png` (512×512 PNG) |
| 피처 그래픽 | `assets/feature-1024x500.png` (1024×500 PNG) |
| 스크린샷 | `store-assets/screenshot-1-hero.png` ~ `screenshot-4-routine.png` (1080×1920, 세로 9:16) |
| 개인정보처리방침 URL | `https://llure99-heo.github.io/skin-balance-android/privacy.html` (GitHub Pages 공개 후) |
| 문의 이메일 | llure99@naver.com |
| 개발자 | 허정배 (Jeongbae Heo) |

## 짧은 소개 (한 줄, 80자 이내)

- 국문: 오늘의 피부 밸런스를 확인하고 부위별 스킨케어 루틴을 챙기는 무료 스킨케어 진단 앱
- 영문: Check today's skin balance and follow a daily routine tailored to each face zone.

## 상세 설명 (국문)

```
피부 밸런스는 얼굴의 다섯 부위(이마·코·왼볼·오른볼·턱) 피부 상태를 확인하고
오늘 바로 따라 할 수 있는 스킨케어 루틴을 정리해 주는 무료 앱입니다.

■ 주요 기능
1. 부위별 피부 진단
   - 이마, 코, 왼볼, 오른볼, 턱의 상태(건성·균형·지성·민감)를 직접 고르거나 사진으로 분석합니다.
   - 얼굴 맵에서 부위를 눌러 바로 조정할 수 있습니다.
2. 사진으로 밝기·붉은기 분석
   - 셀카나 앨범 사진 한 장을 고르면 기기 안에서 부위별 밝기와 붉은기를 계산합니다.
   - 사진은 분석 후 바로 폐기되며 저장하거나 외부로 보내지 않습니다.
3. 오늘의 밸런스 & 맞춤 케어
   - 부위별 상태를 합산한 밸런스 점수(0~100)와 오늘의 피부 타입을 보여 줍니다.
   - 건조·유분·민감 부위에 맞는 아침·저녁 케어 포인트를 안내합니다.
4. 오늘의 스킨케어 루틴 체크
   - 진단 결과에 맞춰 아침 3단계·저녁 3단계 루틴을 자동으로 만들고, 하나씩 체크하며 진행률을 확인합니다.
5. 측정 기록
   - 날짜별 밸런스 점수와 부위 상태를 기록해 최근 30일 흐름을 그래프로 확인합니다.

■ 개인정보와 광고
- 회원가입·로그인이 없으며, 입력한 기록은 기기 안에만 저장됩니다.
- 무료 앱 제공을 위해 Google AdMob 배너·전면 광고가 포함되어 있습니다.
- 사진 분석 결과는 참고용 정보이며 피부과 진료를 대신하지 않습니다.
```

## 상세 설명 (영문)

```
Skin Balance helps you check the condition of five facial zones (forehead, nose,
left cheek, right cheek and chin) and turns them into a simple skincare routine
you can follow today. It is a free app supported by Google AdMob ads.

Key features
- Zone-by-zone skin check: choose dry, balanced, oily or sensitive for each zone,
  or let a single photo estimate brightness and redness on your device.
- Today's balance score: see a 0-100 balance score and your skin type at a glance.
- Personalized care tips for dry, oily and sensitive areas.
- Morning and evening routine checklist with progress tracking.
- History: review your daily balance score and zone states over the last 30 days.

Privacy
- No sign-up or login. Your records stay on your device only.
- Photos are analyzed on-device and are not stored or uploaded.
- The app contains Google AdMob banner and interstitial ads to keep it free.
- Analysis results are for reference only and do not replace medical advice.
```

## 키워드 / 태그

- 국문: 피부, 피부타입, 피부진단, 스킨케어, 루틴, 피부밸런스, 수분, 유분, 민감성, 얼굴사진분석, 셀카분석, 건성, 지성, 복합성, 데일리루틴, 뷰티
- 영문: skin balance, skin type, skincare routine, face analysis, selfie analysis, dry skin, oily skin, sensitive skin, beauty, daily routine

## 심사 제출 시 참고 메모

- **광고 포함**: 무료 + 광고 앱으로 등록하고, 앱 내 개인정보처리방침 모달·`privacy.html`·`docs/privacy.html`에 Google AdMob 광고 포함 사실을 명시했습니다.
- **권한**: 카메라·사진 권한을 별도로 요청하지 않고, 시스템 사진 선택기(`<input type="file" accept="image/*">`)만 사용합니다.
- **개인정보 수집**: 계정·서버 없음. 기록은 `localStorage`에만 저장되고, 앱 내 "기기에 저장된 기록 전체 삭제"로 즉시 삭제할 수 있습니다.
- **테스트 계정**: 로그인이 없어 테스트 계정은 필요 없습니다.
- **개인정보처리방침 URL**: GitHub Pages 공개 후 `https://llure99-heo.github.io/skin-balance-android/privacy.html`.
