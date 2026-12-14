# Tempest Studio

[템페스트 스튜디오 공식 홈페이지](https://tempeststudio.co.kr/)와 토스트 타이쿤(ToastTycoon) 한국어 웹 체험판을 GitHub Pages에서 제공합니다. 공식 문의는 [support@tempeststudio.co.kr](mailto:support@tempeststudio.co.kr)로 받습니다.

## 홈페이지

- `index.html`과 `studio.css`에서 한국어 및 [영어 소개](https://tempeststudio.co.kr/?lang=en)를 관리합니다. 두 언어 모두 `toast-tycoon/`에서 같은 한국어 체험판을 실행합니다. 진행 상황은 플레이한 브라우저에 저장됩니다.
- `assets/toast-hero.svg`는 대표 일러스트이며 `assets/toast-og.jpg`는 공유용 이미지입니다. `assets/toast-play.png`와 `assets/toast-map.png`는 각각 영업 화면과 월드맵 스크린샷입니다.
- 제목에는 [주아체](assets/Jua-OFL.txt)를 사용합니다. 제목이나 버튼 문구를 변경하면 ToastTycoon 저장소의 `Client/assets/resources/Jua.ttf`를 원본으로 사용해 홈페이지 루트에서 `pyftsubset /원본/경로/Jua.ttf --text-file=index.html --flavor=woff --output-file=assets/Jua.woff`를 실행합니다.

## 게임 업데이트

ToastTycoon 저장소의 `Client/`에서 `npm ci`와 `npm run offline`을 실행합니다. 생성된 `dist/ToastTycoon.html`을 이 저장소의 `toast-tycoon/index.html`로 복사한 뒤, 홈페이지와 게임을 함께 확인합니다.

## 운영 파일

- `CNAME`은 공식 도메인 `tempeststudio.co.kr`을 지정합니다.
- `privacy.html`은 Google Play에 등록하는 개인정보처리방침입니다.
- `app-ads.txt`는 광고 판매자 확인 파일입니다. 광고 네트워크가 안내한 항목을 여기에 추가합니다.
