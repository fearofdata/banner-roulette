# 리뷰 대시보드 띠배너 선정 룰렛

잡플래닛 리뷰 대시보드 상단 띠배너 문구 5개를 룰렛으로 정하는 페이지입니다.
진행자가 돌리면, 같은 링크를 열어둔 팀원 화면도 동시에 똑같이 돌아갑니다.

## 링크

- 팀원 공유용 (관람): https://fearofdata.github.io/banner-roulette/
- 진행자용 (호스트): https://fearofdata.github.io/banner-roulette/?host=1

## 쓰는 법

1. 진행자는 ?host=1 링크를 엽니다.
2. 5개 칸을 직접 고치거나, 아래 '팀 슬랙 공모 문구'에서 눌러 넣습니다. (칸을 먼저 고르고 문구를 누르면 그 칸에 들어갑니다)
3. 요이땅! 룰렛 돌리기를 누르면 접속한 관람자 화면이 같은 각도로 같이 돌아가고, 같은 문구가 선정됩니다.
4. 팀원에게는 관람 링크만 공유합니다. 관람자는 '나도 혼자 돌려보기'로 방에 영향 없이 연습할 수 있습니다.

## 실시간 동기화 방식

- MQTT over WebSocket (wss://broker.emqx.io:8084/mqtt, 공개 브로커) — 별도 서버 없이 동작
- 토픽: jobplanet/banner-roulette/20261203-live (retain)
- 진행자의 slots / spinId / startAngle / targetAngle / winnerIdx / winnerText / timestamp를 그대로 받아 같은 시각 기준으로 애니메이션합니다.
- 사내 방화벽에서 WSS가 막히면 자동으로 단독 모드로 떨어지고, 룰렛 자체는 정상 동작합니다.

## 파일

- index.html — 단일 파일 앱 (빌드 없음, GitHub Pages로 서빙)
