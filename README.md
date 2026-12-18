# 이안이 게임

아이패드 사파리에서 바로 열어 플레이하는 정적 웹 게임 모음입니다.

- **부루오** — 한국을 빛낸 100명의 위인들 보드게임/퀴즈 → `/buruoh/`
- **슈퍼퀴즈** — 14가지 퀴즈 · 1,980문항 → `/superquiz/`
  - 기존 8종(국기·수도·자동차·동물·바다 생물·식물·과일·세계 위인): 각 180문항
  - 신규 5종: 한국을 빛낸 위인 100 · 태양계·우주 40 · 음식·세계 요리 100 · 공룡·파충류 100 · 곤충 100
  - 2026-12 추가: 문화유산 100 (국보·보물·유네스코 세계유산 실사 사진)
  - 한 판은 고른 종목에서 랜덤 60문제

## 구성

```
index.html          게임 선택 화면
buruoh/index.html   부루오 (단일 HTML)
superquiz/index.html 슈퍼퀴즈 (단일 HTML)
superquiz/img/      퀴즈 그림 에셋 (flags·cars·animals·sea·plants·fruits·people·heroes·space·food·dino·insects·heritage)
```

서버·데이터베이스 없이 HTML/CSS/JS만으로 동작하며, 외부 CDN이나 폰트를 불러오지 않습니다. 점수·연속 정답 기록은 브라우저 `localStorage`에 저장됩니다.

## 배포

GitHub Pages (`main` 브랜치 루트)로 제공됩니다.
