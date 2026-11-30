# 미나님 비서실 현황판

오월이 만든 공개용 현황판 페이지예요. 개인정보는 담지 않았습니다.

- 페이지: index.html (모바일 우선 대시보드 · 크림/파스텔 톤)
- 메인: 9명 오피스 맵 `office-map.webp` / `office-map.jpg` + 이름 배지 핀 9개
  (핀을 누르면 맵 바로 아래에 그 캐릭터의 역할·오늘 업무가 표시됩니다)
- 탭 5개: 🏢 오피스 · ⚙️ 작업실 · 💬 회의실 · 📅 브리핑 · 📝 메모·링크 (모달 없이 바로 전환)
- 저장: `localStorage` 3키 — `office_memo`, `office_checks`, `office_mgr_tasks`

## 매일 아침 브리핑 고치기

`index.html` 안의 `BRIEFING_DATA` 블록만 고치면 돼요.

- `date`, `dateLabel`, `shortDate`
- `weather` (icon / now / range)
- `greeting`, `summary`, `todayLine`
- `pending[]` — 대기 안건 (title, note, tag: now·week·wait, tagLabel)
- `regular[]` — 정기 작업 (icon, title, when, note)
- `upcoming[]` — 다음에 울릴 알림 (when, what)

캐릭터별 역할·업무 문구는 `ROOMS` 블록에서 고칩니다 (hq·meeting·lounge·clinic·delivery·manager·events·finance·schedule).
