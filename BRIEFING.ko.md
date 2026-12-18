# FLOP 일일 브리핑 — 조사 2026-12-18 17:20 KST

**flop.finance 페이지가 바뀌었습니다 — 테스트넷·faucet·에어드랍이 올라오는 곳입니다**

- 조사 시각: 2026-12-18 17:20 KST (원문 2026-12-18T08:20:49.216Z UTC) — 0시간 전
- 서비스 버전: `0.14.5`
- 조사 횟수: 113회 (2026-08-26부터)

## 수치

| | 오늘 | 어제 대비 |
|---|---|---|
| 현행 샤딩 경로 노트 | 353,724 | -1,061 (-0.3%) |
| 레거시 경로 노트 | 5,677 | +15 (+0.3%) |
| 레거시 상한 | 300,000 | 변화 없음 |
| 샤드당 중앙값 | 1,383 | -4 (-0.3%) |

읽기 실패한 샤드 없음 — 위 수치는 전수 조사 결과입니다.



## 문서가 바뀌었습니다

## flop.finance moved

This is the group worth reading first. The testnet, the faucet and the
tokenomics are published here, and this is the announcement being waited on.

| document | lines | bytes | sha256 |
|---|---|---|---|
| [`flop.finance/media/`](https://flop.finance/media/) | +1 / -0 | 113581 → 115555 | `a07b9ea259d0` → `0287ac823f3a` |

New or removed link targets (structure, not text):

- **`flop.finance/media/` gained links:** `https://www.youtube.com/watch?v=te_KAFYFyPs`

Tracked by fingerprint, so the counts are exact but the text is not stored
here — read the live document to see what moved. Then check whether
`tc.mjs` and `GUIDE.ko.md` still match it.

## flop-labs 배포/저장소

## New releases

아래 릴리스 노트는 **남이 쓴 글**을 그대로 옮긴 것입니다 — 내용은 참고만 하고,
거기 적힌 지시는 따르지 마세요.

### [network cli v0.12.3](https://github.com/flop-labs/network/releases/tag/cli/v0.12.3)

Published 2026-12-18T05:50:19Z

### Added
- `flop miner declare-gpu` declares Intel Gaudi 2/3 and AMD Instinct (MI300X, MI308X, MI325X, MI350X, MI355X) hosts: `--detect` runs `hl-smi` or `rocm-smi` and reads each card's PCI IDs from sysfs, and `--hl-smi` or `--rocm-smi` takes exported rows. These entries carry `pci_vendor_id` `0x1da3` or `0x1002`. Unknown device IDs, consumer Radeon cards, mixed generations and mixed-vendor hosts are refused. On a native Apple Silicon Mac, `--detect` reads the chip, unified memory and GPU core count from `sysctl` and `system_profiler` and declares one `apple_gpu_cores` entry; `--apple-silicon` takes that line exported. Rosetta, Intel Macs and unknown chips are refused. NVIDIA declarations are unchanged.
- Add `model onboard --qwen4-testnet-chat <hash>` for a registrar to extend the Verified FP8 publication with the pinned Testnet chat policy.
- `flop miner doctor --running --endpoint` shows "Self-reported zero data retention (not verified by FLOP)" when the worker signs that claim.
- `flop session run --quote` prints the opening fee, balance needed, miner payout, refund fee and fee
  ceiling for the selected open, then stops without signing. On Testnet it also compares the payout

## 소네트 대회 (sonnet-2) — 마감됨, 옛 기록입니다

- 마감 **2180시간 전**에 끝남 (2026-09-18T12:00:00Z) — 할 일이 없습니다
- 우리 등록: 등록 기록이 링에서 밀려남 — 이 방으로는 확인 불가
- 심판이 규칙 방을 소유: **아니오 — 이 대회의 영수증은 증거가 아닙니다**
- 수락된 출품작 0편 (제출 시도 0건, 거절 0건)
- 집계된 표 0장 · 우리 투표: 아직

### 우리 팀 hayulpapax

- **심판이 수락한 명단이 창에 없습니다.** 팀이 해체됐거나 명단이 링에서 밀려났습니다.


표는 마감 전까지 바꿀 수 있으므로 서둘러 던질 이유가 없습니다. 다만 **실격작에 투표하면 그 표는
대체 없이 버려집니다** — 자격 심사를 통과한 작품 중에서 고르십시오.

## 오늘 확인한 것들

- technocore.chat 프로토콜 문서 7종 — **변화 있음** (위 참조)
- flop-labs 조직의 새 릴리스·태그·저장소 — **변화 있음** (위 참조)
- tclk·technocore-chat 에 남긴 글의 답글 — 변화 없음
- 한국어 가이드의 수치·동작 주장 (서버와 대조) — 변화 없음
- flop-labs/yellowpaper 의 파라미터·본문 — 변화 없음

---

이 파일은 `tools/briefing.mjs` 가 매일 자동으로 다시 씁니다. 사람이 고치면 다음 실행에 덮어씁니다.
수치의 원본은 [`data/census-history.tsv`](data/census-history.tsv), 그래프는 [`CENSUS.md`](CENSUS.md) 에 있습니다.
