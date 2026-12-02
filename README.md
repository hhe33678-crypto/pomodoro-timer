# 🍅 포모도로 타이머

브라우저 안에서만 작동하는 포모도로 타이머예요. DB도 로그인도 없어요.

**바로 쓰기:** https://pomodoro-select.vercel.app

## 스타일 3가지
상단 탭으로 언제든 바꿀 수 있고, 바꿔도 남은 시간이 그대로 이어져요.

| 스타일 | 파일 | 바로 열기 |
|---|---|---|
| 기본 | `basic.html` | https://pomodoro-select.vercel.app/#basic |
| 레트로 픽셀 | `pixel.html` | https://pomodoro-select.vercel.app/#pixel |
| 키네틱 타이포 | `kinetic.html` | https://pomodoro-select.vercel.app/#kinetic |

## 기능
- 시작 / 일시정지 / 초기화
- 집중 시간 고르기: 15·25·50분 또는 1~99분 직접 입력
- 오늘 완료한 포모도로 개수 (브라우저에 저장, 자정에 초기화)
- 끝나면 알림음, 브라우저 탭 제목에 남은 시간 표시

## 구조
- `index.html` — 스타일 선택 화면 (탭 + 세 스타일을 iframe으로 불러옴)
- `basic.html`, `pixel.html`, `kinetic.html` — 각 스타일 타이머 (따로 열어도 작동)

빌드 과정 없는 정적 HTML이라 Vercel에 그대로 배포돼요.

## 배포
GitHub main 브랜치에 커밋하면 Vercel이 자동으로 배포해요.
