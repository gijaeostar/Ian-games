# 이안이 게임

아이패드 사파리에서 바로 열어 플레이하는 정적 웹 게임 모음입니다.

- **부루오** — 한국을 빛낸 100명의 위인들 보드게임/퀴즈 → `/buruoh/`
- **슈퍼퀴즈** — 8가지 퀴즈(국기·동물·바다 생물·자동차·과일·식물·수도·인물) → `/superquiz/`

## 구성

```
index.html          게임 선택 화면
buruoh/index.html   부루오 (단일 HTML)
superquiz/index.html 슈퍼퀴즈 (단일 HTML)
superquiz/img/      퀴즈 그림 에셋 (flags·animals·sea·cars·fruits·plants·people)
```

서버·데이터베이스 없이 HTML/CSS/JS만으로 동작하며, 외부 CDN이나 폰트를 불러오지 않습니다. 점수·연속 정답 기록은 브라우저 `localStorage`에 저장됩니다.

## 배포

GitHub Pages (`main` 브랜치 루트)로 제공됩니다.
