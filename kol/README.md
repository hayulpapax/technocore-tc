# kol/ — FLOP KOL 활동용 주제 모으기

X(@KuingBoy)에 하루 2번 올릴 FLOP 관련 카드 영상 묶음을 준비하는 폴더입니다.
**올리는 것은 사람이 직접 합니다.** 여기 있는 어떤 것도 X 에 자동으로 글을 쓰지 않습니다.

> ⚠️ 이 저장소는 **공개**입니다. 지갑 주소·개인키·시드 문구·추천 코드·이메일 주소·
> 계정 비밀번호는 이 폴더 어디에도 쓰지 마십시오.

## 하루 흐름 (KST)

| 시각 | 누가 | 무엇 |
|---|---|---|
| 05:00·06:00 | GitHub Actions `kol-collect.yml` | @flop_labs · @CryptoHayes 자기 글(지난 30시간)을 `raw/날짜.json` 에 저장 (두 번 돌려 빠진 실행을 메움) |
| 06:30 | Grok 예약 작업 | 콜러·발굴 계정 글을 `[FLOP-KOL] 날짜` 메일로 보냄 |
| 07:10 | 클라우드 루틴 (`routine-prompt.md`) | 1번 묶음(12:30 게시용)을 만들어 flop-kol 채널에 JSON 으로 보고 (루틴은 저장소에 못 씀) |
| 07:10 직후 | flop-kol 채널 → KOL 작업 스레드 | 받은 JSON 을 `inbox/날짜.json`·`.md`, `history.md` 에 저장 |
| 14:00·15:00 | GitHub Actions | `raw/날짜.json` 에 오후 글 추가 |
| 16:10 | 클라우드 루틴 → flop-kol 채널 | 2번 묶음(21:00 게시용), 같은 방식으로 같은 파일에 추가 |
| 12:30 · 21:00 | 사람 | 영상 페이지에서 MP4 를 만들어 X 에 직접 게시 |

## 파일

| 경로 | 쓰는 쪽 | 내용 |
|---|---|---|
| `raw/YYYY-MM-DD.json` | Actions | 공식·관계자 계정 글 원문 (그대로 옮긴 것, 판단 없음). `accounts` 에 계정별 읽기 성공 여부와 마지막 글 시각 |
| `inbox/YYYY-MM-DD.json` | 루틴 결과를 flop-kol 채널이 저장 | 그날의 묶음 (영상 페이지가 읽는 형식, 아래) |
| `inbox/YYYY-MM-DD.md` | 루틴 결과를 flop-kol 채널이 저장 | 같은 내용을 사람이 읽기 좋게 |
| `my-notes.md` | 사람 · PC 의 FLOP 세션 | 내가 이미 쓴 글, 피할 주제, 반응 좋았던 글, 이번 주 방향 |
| `history.md` | 루틴 결과를 flop-kol 채널이 저장 | 지난 묶음 한 줄 기록 (중복·음악 반복 방지) |
| `music.csv` | 사람 | 배경음악 목록 (파일은 저장소에 없음, 아래) |
| `routine-prompt.md` | 사람 | 클라우드 루틴 지시문 |
| `video/index.html` | — | 카드 영상 만드는 페이지 |

## inbox 형식

```json
{
  "date": "2026-12-12",
  "bundles": [
    {
      "slot": 1,
      "post_at": "12:30",
      "topic": "한 줄 주제",
      "why": "왜 지금 이 주제인지 한 줄",
      "pages": [
        { "kicker": "FLOP 테스트넷", "title": "첫 장 제목", "body": "본문 두세 줄", "photo": 0 }
      ],
      "photo_query": ["water faucet drop", "graphics card gpu"],
      "photos": [
        { "provider": "unsplash", "id": "…", "url": "https://images.unsplash.com/photo-…&w=1080",
          "author": "작가 이름", "author_url": "https://unsplash.com/@…", "page_url": "https://unsplash.com/photos/…" }
      ],
      "x_text": "X 에 붙일 글. 첫 280자 안에 요점.",
      "evidence": [
        { "url": "https://x.com/flop_labs/status/…", "by": "@flop_labs", "label": "공식" }
      ],
      "music": { "mood": "calm", "file_name": "calm/….mp3", "title": "…" },
      "aspect": "4:5",
      "caution": ""
    }
  ]
}
```

- `pages` 는 4~6장. 첫 장은 표지, 마지막 장은 출처·마무리.
- `evidence` 의 `url` 은 **글 하나의 주소**(…/status/숫자)만. 없으면 그 주제를 쓰지 않음.
- `caution` 은 사칭·스캠 의심처럼 사람이 알아야 할 것이 있을 때만.
- `photos` (없어도 됨, 0~3장): 무료 배경 사진. 다올 카드뉴스와 같은 방식 — **Unsplash**(루틴의 Unsplash 연결로 검색·다운로드 기록),
  Pexels·Pixabay 도 형식은 같음. `url` 은 `images.unsplash.com` · `images.pexels.com` · `cdn.pixabay.com` 주소만 받음(그 밖은 버림).
  파일은 저장소에 넣지 않고 원래 주소에서 바로 불러옴.
- `pages[].photo` (없어도 됨): 그 장을 또렷한 사진 배경으로 쓸 때 `photos` 의 번호. 표지는 지정이 없으면 0번.
  지정 없는 가운데 장은 사진을 흐리게 깔고, 마지막 장은 사진 없이 출처 모음.
- 출처 표기: 사진을 쓴 장 아래에 `Photo: 작가 / Unsplash`, 마지막 장에 이 묶음 사진 작가 모두. X 글에는 따로 안 붙여도 됨(영상 안에 표기).
- `photo_query` (없어도 됨): 루틴이 사진을 찾을 때 쓴 영어 검색어. 다음에 비슷한 사진을 피하는 데 씀.

## 배경음악

음악 파일은 저장소에 **넣지 않습니다** (Pixabay 약관은 음악 파일만 따로 배포하는 것을 허용하지 않음).
`music.csv` 는 제목·분위기 목록만 있고, 실제 파일은 내 PC 나 Google Drive 의 다올 음악 모음에서 골라
영상 페이지에 직접 넣습니다.

- `usable=yes` : Pixabay 곡 (출처 표기 없이 영상에 사용 가능)
- `usable=check-license` : Mixkit 곡. 약관을 직접 확인하기 전에는 쓰지 않음

## 영상 페이지

`video/index.html` — 브라우저에서 열어 `inbox/날짜.json` 을 불러오면 묶음별로 카드를 그리고,
음악 파일을 고르면 전환 효과와 음악을 넣은 MP4 를 만듭니다. 모든 처리는 내 브라우저 안에서만 합니다.
X 글은 「글 복사」 단추로 복사해 붙입니다.

## 공식 출처 (2026-12-11 flop.finance/official 기준)

- X: **@flop_labs** 만 공식. 유튜브·틱톡 @flop_labs, GitHub flop-labs
- 도메인: flop.finance, ask.flop.finance, docs.flop.network, flop.network(및 하위), flopscan.io
- 공식 디스코드·텔레그램·레딧·미디엄 **없음**. 토큰·민트·클레임·에어드랍 **진행 중인 것 없음**.
  FLOP 은 시드 문구나 입금을 요구하지 않음 → 그런 글은 「사칭 의심」으로 분류
