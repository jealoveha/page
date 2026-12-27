# 내 페이지 모음 허브 (page)

작업일지·프로모션 캘린더·독후감 서재·가족 포켓몬 대시보드로 한 번에 이동하는 개인 링크 허브입니다.

**바로 열기:** https://jealoveha.github.io/page/

- `index.html` **한 파일**로 동작하는 순수 HTML/CSS 페이지입니다(JavaScript 0, 외부 CDN·폰트·라이브러리 0).
- DB 연결이 전혀 없습니다. Supabase 키·사용자 데이터·실명·지명·이메일이 소스에 들어 있지 않습니다.
- 썸네일 7장은 모두 `thumbs/*.jpg` (640×400, 16:10, JPEG quality 82, 36~59KB)이며 전부 **가상 예시 데이터**로 만든 화면입니다.

## 카드 구성 (순서 고정)

| 그룹 | 순서 | 제목 | 링크 | 썸네일 |
|---|---|---|---|---|
| 내 작업 | 1 | 작업일지 | https://jealoveha.github.io/writing-log/ | `thumbs/writing-log.jpg` |
| 내 작업 | 2 | 프로모션 | https://jealoveha.github.io/promo-cal/ | `thumbs/promo-cal.jpg` |
| 내 작업 | 3 | 독후감 | https://jealoveha.github.io/reading-log/ | `thumbs/reading-log.jpg` |
| 포켓몬 대시보드 | 1 | 우리집 | https://jealoveha.github.io/family-pokemon/ha-ha/ | `thumbs/ha-ha.jpg` |
| 포켓몬 대시보드 | 2 | 윤율이 | https://jealoveha.github.io/family-pokemon/yoon-yul/ | `thumbs/yoon-yul.jpg` |
| 포켓몬 대시보드 | 3 | 현우현아 | https://jealoveha.github.io/family-pokemon/woo-ah/ | `thumbs/woo-ah.jpg` |
| 포켓몬 대시보드 | 4 | 소미네 | https://jealoveha.github.io/family-pokemon/somi/ | `thumbs/somi.jpg` |

- 카드 전체가 `<a class="card" href="...">` 링크이고 `target` 이 없어 같은 탭에서 바로 열립니다(모바일·아이패드용).
- 상단 그룹(3장)과 하단 그룹(4장) 사이에는 여유 있는 여백(데스크톱 52px + 30px, 모바일 26px + 16px)과 은은한 구분선(`border-top`), 작은 라벨(`내 작업` / `포켓몬 대시보드`)이 있습니다.

## 디자인

- 모던 웜화이트 `#f6f5f1` 배경 + 화이트 카드 `#ffffff` + 잉크 네이비 `#1e293b` — `writing-log`·`reading-log`·`promo-cal` 과 같은 톤.
- 썸네일은 16:10 비율 · 둥근 모서리(12px) · 은은한 테두리 · `object-fit: cover; object-position: top center`.
- 카드 호버/탭 시 `transform: translateY(-2px)` + 그림자 강조(0.2s), `:active` 는 살짝 눌림, `:focus-visible` 은 잉크색 테두리.
- 반응형: 1180px 이상 상단 3열·하단 4열, 621~900px 상단 3열·하단 4열(여백 축소), 620px 이하 **2열**(상단 2+1, 하단 2×2). 390px 모바일에서 가로 넘침 0, 844px 높이 한 화면에 들어옵니다.

## 파일

```
index.html          허브 페이지 (원본: work/page/index.html 과 같은 내용)
thumbs/*.jpg        썸네일 7장 (640×400, 16:10)
.nojekyll           GitHub Pages Jekyll 처리 끄기
README.md           이 문서
```

## 썸네일은 어떻게 만들었나 (개인정보 0%)

| 썸네일 | 원본 | 데이터 |
|---|---|---|
| `writing-log.jpg` | `work/github-writing-log/index.html` 1180×820 캡처 → 위 기준 16:10 크롭 | 가상 작품 `은빛 항해일지`·가상 기록. Supabase 요청은 Playwright route mock(빈 응답) |
| `promo-cal.jpg` | `downloads/promo-cal-app-main.png` (2880×1720) → 16:10 안에 전체를 줄여 위아래를 배경색으로 채움 | 가상 소설 `은빛 항해일지`·`달빛 정원의 약속`·`겨울 우체국` |
| `reading-log.jpg` | `downloads/reading-log-live.png` (1180×860) → 위 기준 16:10 크롭 | 테스트 픽스처 책 10권(채식주의자·소년이 온다 등) |
| `ha-ha.jpg`, `yoon-yul.jpg`, `woo-ah.jpg`, `somi.jpg` | `work/github-family-pokemon/<폴더>/index.html` 1180×820 캡처 → 위 기준 16:10 크롭 | localStorage 가상 seed(포켓몬·경험치·도감·오늘 완료) + Supabase/Open-Meteo route mock |

- 다시 만들기: `LD_LIBRARY_PATH=/workspace/tmp/libs/usr/lib/x86_64-linux-gnu TMPDIR=/workspace/tmp python3 work/page/tools/make_thumbs.py`
- 4개 포켓몬 썸네일은 실제 DB 를 읽지 않습니다(서버 GET 은 전부 빈 배열 mock). 화면에 보이는 이름은 페이지에 원래 표시되는 `아빠·엄마·하진·하늘` / `윤이·율이` / `현우·현아` / `소미·가주` 뿐입니다.

## 검증

```
LD_LIBRARY_PATH=/workspace/tmp/libs/usr/lib/x86_64-linux-gnu TMPDIR=/workspace/tmp \
  python3 work/page/test_page.py                          # 로컬(이 폴더) 검증 + downloads/page-hub-preview.png · page-hub-mobile.png
LD_LIBRARY_PATH=... python3 work/page/test_page.py https://jealoveha.github.io/page/   # 라이브 검증 + page-hub-live.png · page-hub-mobile-live.png
```

- 7개 카드 제목·URL·순서, 같은 탭 링크, 7개 썸네일 HTTP 200·`naturalWidth>0`·16:10·`object-cover`·용량,
  그룹 간격(>=32px), 호버 `translateY(-2px)`, 1440/1180/768/390 가로 넘침 0·JS 오류 0·열 수, 개인정보 무포함을 검사합니다.

## 배포 (GitHub Pages)

`main` 과 `gh-pages` 두 브랜치에 **같은 커밋**을 푸시합니다(Pages 소스 `gh-pages`, `writing-log`·`reading-log` 와 같은 방식).

```
cd work/github-page
git push origin main && git push origin main:gh-pages
gh api /repos/jealoveha/page/pages     # status: "built" 확인
```

## 카드 추가·수정

1. `work/page/index.html` 에서 해당 `<li class="cell">…</li>` 블록을 복사해 제목·`href`·`thumbs/…jpg` 만 바꿉니다.
2. 새 썸네일은 640×400(16:10) JPEG 로 `thumbs/` 에 넣습니다(개인정보가 보이지 않는지 꼭 확인).
3. `work/page/index.html` 을 이 폴더의 `index.html` 로 복사 → `work/page/test_page.py` 통과 확인 → 커밋·푸시.
