# 얼굴 가림 (오프라인 모바일 앱)

사진 속 얼굴을 자동으로 찾아 모자이크·블러·검정 칠로 가리는 앱입니다.
**인터넷 연결이 전혀 없어도 동작합니다.** 얼굴 검출 모델, 라이브러리, 글꼴이 모두 앱 안에 들어 있고,
페이지의 CSP(`connect-src 'self'`)가 외부 요청을 모두 막습니다.

- 얼굴 검출: face-api(@vladmandic/face-api 1.7.15), SSD MobileNet v1 + Tiny Face Detector
- 앱 껍데기: Capacitor 9 (Android / iOS)
- 여러 장 한 번에: 갤러리에서 여러 장을 고르면 순서대로 얼굴을 찾고, 위쪽 사진 줄에서 사진을 바꿔 가며 확인한 뒤 "모두 저장"·"모두 공유"로 한 번에 내보냅니다.
- 확대: 두 손가락으로 벌려 최대 12배까지 확대하고 두 손가락으로 끌어 옮깁니다. 사진 오른쪽 아래 −, +, 맞춤 버튼도 있습니다.
- 자르기: 사진마다 자유·1:1·4:3·3:4·16:9 비율로 자를 수 있습니다. 원본은 그대로 두고 저장할 때만 잘립니다.
- 용량 줄이기: 긴 변 최대 크기(원본~800px), 형식(JPG·WebP·PNG), 화질을 고르면 예상 용량을 바로 보여 줍니다.
- 저장: Android는 `Pictures/FaceBlur`, iOS는 파일 앱 › 얼굴 가림 › FaceBlur. 공유 버튼으로 다른 앱에 보낼 수도 있습니다.

## 폴더 구성

| 경로 | 내용 |
|---|---|
| `www/index.html` | 앱 화면과 동작 전체 |
| `www/face-api.js` | 얼굴 검출 라이브러리(TensorFlow.js 포함) |
| `www/model/` | 검출 모델 가중치 |
| `www/fonts/` | Pretendard 글꼴 |
| `www/licenses.json` | 앱 안 "오픈소스 라이선스" 화면에 보여 줄 라이선스 정보 |
| `THIRD_PARTY_NOTICES.txt` | 같은 내용을 텍스트 파일로 정리한 고지문 |
| `android/` | 안드로이드 프로젝트 |
| `ios/` | iOS(Xcode) 프로젝트 |

## 안드로이드에 바로 설치

아래 "직접 빌드하기"로 만든 `app-debug.apk`를 휴대폰으로 옮겨 열면 됩니다("출처를 알 수 없는 앱" 설치 허용 필요).
또는 USB로 연결한 뒤:

```bash
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

## 직접 빌드하기

준비물: Node.js 24 이상, JDK 21, Android SDK(platform 37, build-tools 37).

```bash
npm install
```

```bash
npx cap sync
```

```bash
cd android && ./gradlew assembleDebug
```

결과: `android/app/build/outputs/apk/debug/app-debug.apk`

배포용(서명된) 빌드는 Android Studio에서 `android/` 폴더를 열고 Build › Generate Signed App Bundle / APK를 쓰세요.
배포 전에 `capacitor.config.json`의 `appId`(`com.example.faceblur`)를 자신의 것으로 바꾸고 `npx cap sync`를 다시 실행하세요.

## iOS 빌드

Mac과 Xcode가 필요합니다.

```bash
npx cap sync ios
```

```bash
npx cap open ios
```

Xcode에서 Signing & Capabilities의 Team을 지정한 뒤 기기에서 실행합니다.

## 오픈소스 라이선스

조절 패널 맨 아래 "오픈소스 라이선스"를 누르면 포함된 구성 요소와 라이선스 전문을 볼 수 있습니다.
라이브러리를 추가하거나 버전을 바꾸면 `www/licenses.json`과 `THIRD_PARTY_NOTICES.txt`도 함께 고쳐 주세요.

## 화면을 고친 뒤

`www/` 안의 파일을 고쳤다면 `npx cap sync`를 실행한 다음 다시 빌드하세요.
