# Tempest Studio

[템페스트 스튜디오 공식 홈페이지](https://tempeststudio.co.kr/)와 토스트 타이쿤(ToastTycoon) 한국어 웹 체험판을 GitHub Pages에서 제공합니다. 공식 문의는 [support@tempeststudio.co.kr](mailto:support@tempeststudio.co.kr)로 받습니다.

## 홈페이지

- `index.html`과 `studio.css`에서 한국어 및 [영어 소개](https://tempeststudio.co.kr/?lang=en)를 관리합니다. 두 언어 모두 `toast-tycoon/`에서 같은 한국어 체험판을 실행합니다. 진행 상황은 플레이한 브라우저에 저장됩니다.
- v9에서는 6개 동네에 가게 42곳을 엽니다. 각 동네에서 노점으로 시작해 일곱 번째 가게인 푸드 홀까지 키워 보세요. 나무 메뉴판을 누르고 말풍선 안의 코인 버튼으로 메뉴를 강화하세요. 아래 **메뉴**에서는 묶음 강화와 홍보를 할 수 있습니다. **가게 강화**에서는 서빙 알바와 손님 초대로 시작해 8가지 매장 강화를 엽니다. 메뉴를 강화하면 철판을 선물로 받습니다. 철판 한 대마다 직원 한 명이 붙고 구운 토스트를 손님에게 직접 건넵니다. 철판을 따로 눌러 조리를 돕거나 쓰레기를 치워 피버 게이지를 채우세요. 피버를 켜면 20초 동안 가게가 두 배 속도로 움직입니다. 돌아오면 오프라인 수익을 받거나 두 배 보상을 선택할 수 있습니다.
- 왼쪽 아래 **토스트 컵**에서 42개 장소와 **오늘의 대회**에 도전합니다. 주문 수량보다 토스트를 한 장 더 주면 콤보가 발동합니다. 기존 재료 조합 게임은 **더보기 → 레시피 도전**에 있습니다.
- 지도에서 이전 매장과 영업 중인 매장을 볼 수 있습니다. 다음 매장은 출발한 뒤에 공개됩니다. 매장 코인과 팁을 정산하고 새 매장은 1코인으로 시작합니다. 보석과 직원, 컵 코인은 유지합니다. 업데이트 전 공용 잔액에서 쓰지 않은 금액은 첫 이동 때 컵 지갑으로 옮깁니다.
- `assets/toast-hero.svg`는 대표 일러스트이며 `assets/toast-og.jpg`는 공유용 이미지입니다. 버터 마을 포장마차 화면은 `assets/toast-street.png`에, 토스트 컵 경기 화면은 `assets/toast-cup.png`에 저장합니다. 스크린샷은 864 × 1728 픽셀로 준비합니다.
- 제목에는 [주아체](assets/Jua-OFL.txt)를 사용합니다. 제목이나 버튼 문구를 변경하면 ToastTycoon 저장소의 `Client/assets/resources/Jua.ttf`를 원본으로 사용해 홈페이지 루트에서 `pyftsubset /원본/경로/Jua.ttf --text-file=index.html --flavor=woff --output-file=assets/Jua.woff`를 실행합니다.

## 게임 업데이트

ToastTycoon 저장소의 `Client/`에서 `npm ci`와 `npm run offline`을 실행합니다. 생성된 `dist/ToastTycoon.html`을 이 저장소의 `toast-tycoon/index.html`로 복사한 뒤, 홈페이지와 게임을 함께 확인합니다.

## 운영 파일

- `CNAME`은 공식 도메인 `tempeststudio.co.kr`을 지정합니다.
- `privacy.html`은 Google Play에 등록하는 개인정보처리방침입니다.
- `app-ads.txt`는 광고 판매자 확인 파일입니다. 광고 네트워크가 안내한 항목을 여기에 추가합니다.
