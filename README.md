# kospi-signal-data

코스피·코스닥 다음 거래일 예측 신호의 **정적 JSON 배포 저장소**.
안드로이드 앱 *코스피 시그널*과 웹앱이 이 데이터를 읽어 표시한다.

- `data/latest.json` — 다음 거래일 방향 신호 + ⚡변동성 경보 (코스피·코스닥)
- `data/history.json` — 최근 거래일 룩어헤드 차단 replay → 실제 적중 이력

## 갱신 방식

예측 엔진은 별도(비공개) 저장소에 있고, 로컬에서 평일 14시경
`publish_data.py` 가 최신 데이터로 위 JSON을 생성 → 이 저장소에 commit/push.
GitHub Pages(`https://wailfate.github.io/kospi-signal-data/`)가 서빙한다.

> ⚠ 교육·검증용. 투자 판단과 책임은 본인에게 있습니다.
