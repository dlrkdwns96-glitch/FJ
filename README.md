# cAt 🐱

토익 올인원 30일 학습 웹앱. 설치 없이 브라우저에서 `index.html`을 열면 바로 쓸 수 있어요.

## 담긴 내용

- **단어 3,000** — 하루 100개 × 30일. 타이핑으로 확인하고, 3번 쓰고 넘어가며, 25단어마다 중간 시험을 봐요. 틀린 단어는 복습 노트에서 반복 학습해요.
- **문법** — 1~5형식 · 기본기 · TOEIC 빈출 12 · Part 5 실전 20 · to부정사 · 해석 연습 30문장 · 명사 역할 · 퀴즈 30, 총 8개 섹션.
- **리스닝** — 30일치 36세트(Day 1~30 + Part 2·3·4 보강 세트), mp3 음원 포함.
- **뉴닉 뉴스** — 한글 · English 함께 보는 뉴스 읽기.
- **고양이 200마리** — 5가지 스타일(patch · village · sticker · knit · clay) 40마리씩, 스타일마다 스프라이트 시트 1장 (`cats/`).
- **기록** — 공부 시간, 연속일, 주간 차트, XP · 배지. 진행 상황은 브라우저(localStorage)에 저장돼요.

## 파일 구성

- `index.html` — 앱 전체 (단어 · 문법 · 리스닝 · 뉴스 · 고양이 도감)
- `data-01.js` ~ `data-06.js` — 단어 데이터 (3,000개)
- `audio-d01.mp3` ~ `audio-d30.mp3` — Day별 단어 발음 음원
- `lc-d01.mp3` ~ `lc-d30.mp3`, `lc-p2-*.mp3` ~ `lc-p4-1.mp3` — 리스닝 음원 (36세트)
- `patch-cats.webp` — 앱에 쓰는 기본 고양이 스프라이트 (40마리, 8×5)
- `wimg-d1-*.jpg`, `cat-mascot.png` — Day 1 단어 이미지와 마스코트
- `cats/` — 고양이 스프라이트 5종 (`patch-cats.webp`, `village-cats.webp`, `sticker-cats.webp`, `knit-cats.webp`, `clay-cats.webp`)
