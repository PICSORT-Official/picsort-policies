# PIC'SORT · AI 처리 정책

PIC'SORT가 외부 AI 서비스에 사진 분석을 요청할 수 있는 범위를 공개하는 저장소입니다. 서비스별로 분석 요청과 자동 분류를 허용하는지 안내합니다.

## 앱에서 확인하는 내용

- 사용자가 선택한 AI 서비스의 이용 가능 여부
- 자동 분류 허용 여부와 서비스별 데이터 처리 안내
- 정책 개정 번호, 적용 기간, 연결된 이용약관 버전

앱은 공개 정책과 기기에서 선택한 동의 범위를 함께 확인합니다. 정책을 게시해도 사용자의 동의 범위가 넓어지지는 않습니다.

## 정책 파일

판매용 앱은 이 저장소의 `main` 브랜치 최상위에 있는 `policy.signed.json`을 읽고 서명과 유효기간을 확인합니다. 유효한 정책을 확인할 수 없으면 외부 AI 전송을 보류합니다. 기기 내에서만 처리하는 정리 기능은 계속 사용할 수 있습니다.

이 문서는 앱의 정책 확인 방식에 대한 안내입니다. 이용약관과 개인정보처리방침은 앱에서 각각 확인해 주세요.

## 개인정보 보호

이 저장소는 누구나 볼 수 있습니다. 문의하실 때는 앱의 **설정 → 도움말**을 이용해 주세요. 이곳에 사진, API 키, 결제 내역 또는 기기 기록을 올리지 마세요.

---

### About this repository

PIC'SORT uses the signed policy to check which external AI services can process photos and whether automatic sorting is available. The app also checks the permissions you granted. If it cannot verify a valid policy, it pauses external requests. On-device organization remains available.

This repository is public. For support, use **Settings → Help** in the app. Please keep photos, API keys, purchase details and device logs private.
