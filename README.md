# 미나님 비서실 현황판

오월이 만든 공개용 현황판 페이지예요. 개인정보는 담지 않았습니다.

- 페이지: index.html (모바일 우선 대시보드)
- 히어로 이미지: hero-office.webp (기존 오피스 맵 렌더를 따뜻한 톤으로 다듬어 사용)
- 오피스 맵(이전 화면용 보관): office-map.webp / office-map.jpg

## 매일 아침 브리핑 고치기

`index.html` 안의 `BRIEFING_DATA` 블록만 고치면 돼요.

- `date`, `dateLabel`, `shortDate`
- `weather` (icon / now / range)
- `greeting`, `summary`, `todayLine`
- `pending[]` — 대기 안건 (title, note, tag: now·week·wait, tagLabel)
- `regular[]` — 정기 작업 (icon, title, when, note)
- `upcoming[]` — 다음에 울릴 알림 (when, what)
