---
created: 2026-12-06 18:05
source: claude
model: claude-opus-5-5
topic: rram
status: unread
summary: "RRAM 논문 번호 규칙(분석 대상만 번호, ! → 최대값+1), PDF 폴더 규칙, 분석 방법 약어(wiki, w1~w4 등), 논문×방법 현황표"
summary_date: 2026-12-06
tags:
  - paper-tracker-index
  - rram
updated: 2026-12-06 19:16
---

## 논문 분석 현황

![[논문 분석 현황.base]]

## 분석 방법 약어

| 약어 | 뜻 | 결과 위치 |
|---|---|---|
| wiki | old CMDS (첫 wiki, `10_RRAM/home-llm-wiki`) | 40. Paper Analyses 허브 |
| w1 | Karpathy 옵시디언 플러그인 ([gd4ai/obsidian-llm-wiki](https://github.com/gd4ai/obsidian-llm-wiki)) | RRAM 결과 없음 (`minpjnb/wiki` 비어 있음) |
| w2 | llm-wiki-plugin, Claude Code 커뮤니티 플러그인 ([praneybehl/llm-wiki-plugin](https://github.com/praneybehl/llm-wiki-plugin)) | 결과 못 찾음 |
| w3 | [nvk/llm-wiki](https://github.com/nvk/llm-wiki) | `wiki-claude/hub/topics/rram`, `rram-reliability` |
| w4 | new CMDS (프롬프트 수정 예정) | `rram-llm-wiki`, `work-llm-wiki` 의 40. Paper Analyses |
| sci | claude science | `paper_claude/results_claude_science` |
| v1.0 | claude Core 프롬프트 v1.0 | 아직 없음 |
| g1 | gpt master prompt v2.0 이후 | `_pre/05`, `06`, `07`, `08`, `paper_gpt/09-016` |
| g2 | gpt 2번 방법 (미정) | 아직 없음 |
| core | claude Core 프롬프트 v0.2~v0.6 (v1.0 이전 시험) | `paper_claude` |
| gpt | master v2.0 이전 gpt 결과 (미분류) | `_pre/016_gpt(결과) v1.0` |

> [!warning] wiki (old CMDS) 는 참고 자료로 쓰지 않아요
> 사회과학식 분석 틀, 비과학적 문체, 틀을 채우느라 생긴 hallucination이 섞여 있어요. 새 분석을 할 때 AI가 이 wiki를 읽어 문체나 방법을 따라 하지 않게 해요. 이 표의 `wiki` 칸은 "예전에 그 방법으로 돌렸다"는 기록일 뿐이에요.

노트의 `methods` 에 약어를 넣으면 표에 ✓가 생겨요. 결과 노트 링크는 각 논문 노트의 "분석 결과" 아래에 적어요. w3·w4 결과는 이 볼트 밖에 있어서 `file:///` 링크로 열려요.

## 번호 규칙

- **세 자리 번호는 분석했거나 분석할 논문에만 붙여요.** 나머지 PDF는 `000_연도_제1저자_핵심어.pdf` 로 둬요.
- 분석하고 싶은 PDF는 이름 앞에 `!`를 붙여요 (`!000_2019_Wang_...pdf`). 아래 스크립트를 실행하면 **지금까지 쓴 최대 번호 + 1** 이 붙어서 `!026_2019_Wang_...pdf` 가 되고, 논문 노트도 생겨요.
- 번호는 한 번 붙이면 바꾸지 않고, 지운 논문의 번호도 다시 쓰지 않아요. 001~024는 old wiki 번호 그대로예요. 현재 최대 번호는 **025** 예요.
- PDF 원문: `C:\obsidian-vault-nb\paper_source` 아래 종류별 폴더 (10_research, 20_review, 30_book-chapter, 40_methods). 막 받은 PDF는 00_inbox (스크립트가 훑지 않음), 중복·zip·작업 폴더는 90_archive.
- 001~024 의 PDF는 old wiki 폴더(`home-llm-wiki/10. Raw Sources/12. Papers`)에 그대로 있어요.
- 영어 원문 md와 figure 묶음은 `sources/NNN_연도_저자_핵심어/` 에 둬요.
- figure 파일 이름: `NNN_fig01.png` (두 자리), 부분 그림 `NNN_fig03b.png`, 보충 자료 `NNN_figS01.png`, 표 이미지 `NNN_tab01.png`. 논문 그림이 아닌 직접 그린 그림은 `NNN_설명.png` (예: `023_leak-vs-rows.png`). 임베드는 `![[NNN_figs/NNN_fig01.png|Fig. 1]]`.
- **주의:** old wiki ingest 는 자기 마지막 번호 + 1로 번호를 매겨서 025와 겹칠 수 있어요. wiki에 넣을 일이 있으면 이 스크립트로 먼저 번호를 받으세요.

## 갱신 방법

PDF 이름에 `!`를 붙이거나 뗐을 때, 또는 새 PDF를 종류 폴더에 넣었을 때 실행해요. 노트의 pdf·priority·type 과 아래 표만 바뀌고, 노트의 다른 내용은 건드리지 않아요. 먼저 `--dry` 로 무엇이 바뀌는지 볼 수 있어요.

```powershell
python "C:\obsidian-vault-nb\minpjnb\10_RRAM\11_RRAM_논문_분석_방법_연구\00_논문_현황\_tools\sync_papers.py" --dry
python "C:\obsidian-vault-nb\minpjnb\10_RRAM\11_RRAM_논문_분석_방법_연구\00_논문_현황\_tools\sync_papers.py"
```

## 현황표 (Bases 없이 보는 정적 표)

<!-- AUTO-TABLE START -->
_자동 생성: 2026-12-06 18:47 (sync_papers.py)_

| No | 논문 | 종류 | wiki | w1 | w2 | w3 | w4 | sci | v1.0 | g1 | g2 | core | gpt |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 001 | [[001_2018_Xu_retention-high-temp-forming]] | research | ✓ |  |  |  | ✓ |  |  |  |  | ✓ |  |
| 002 | [[002_2018_Fukuyama_endurance-stressed-retention]] | research | ✓ |  |  |  |  |  |  |  |  |  |  |
| 003 | [[003_2017_Hayakawa_endurance-program-time-tradeoff]] | research | ✓ |  |  |  |  |  |  |  |  |  |  |
| 004 | [[004_2017_Maeda_lrs-error-recovery]] | research | ✓ |  |  |  |  |  |  |  |  |  |  |
| 005 | [[005_2020_Wiefels_hrs-instability]] | research | ✓ |  |  |  |  |  |  |  |  |  |  |
| 006 | [[006_2016_Ielmini_metal-oxide-switching-mechanisms]] | review | ✓ |  |  |  | ✓ |  |  |  |  |  |  |
| 007 | [[007_2015_Ambrogio_noise-broadening-array]] | research | ✓ |  |  |  |  |  |  |  |  |  |  |
| 008 | [[008_2015_Ambrogio_noise-broadening-cell]] | research | ✓ |  |  |  |  |  |  |  |  |  |  |
| 009 | [[009_2015_Ambrogio_hfo2-retention-statistics]] | research | ✓ |  |  |  | ✓ | ✓ |  |  |  | ✓ |  |
| 010 | [[010_2026_Ricci_passive-crossbar-uniformity]] | research |  |  |  |  |  |  |  |  |  |  |  |
| 011 | [[011_2026_vanDijk_erram-28nm-product-reliability]] | research | ✓ |  |  |  | ✓ |  |  |  |  |  |  |
| 012 | [[012_2023_Wu_rram-12ffc-finfet]] | research | ✓ |  |  |  | ✓ |  |  |  |  |  |  |
| 013 | [[013_2017_Nminibapiel_read-fluctuation-program-verify]] | research | ✓ |  |  | ✓ |  |  |  |  |  |  |  |
| 014 | [[014_2022_Peters_erram-28nm-reliability]] | research | ✓ |  |  |  | ✓ |  |  |  |  |  |  |
| 015 | [[015_2015_Fantini_hfo2-program-instability]] | research | ✓ |  |  |  |  |  |  |  |  |  |  |
| 016 | [[016_2021_Chih_envm-design-challenges]] | research | ✓ |  |  |  |  | ✓ |  | ✓ |  | ✓ | ✓ |
| 017 | [[017_2017_Nminibapiel_read-fluctuation-endurance]] | research | ✓ |  |  |  |  |  |  |  |  |  |  |
| 018 | [[018_2023_Grossi_28nm-automotive-rram]] | research | ✓ |  |  |  |  |  |  |  |  |  |  |
| 019 | [[019_2022_Molas_high-temp-ereram]] | research | ✓ |  |  |  |  |  |  |  |  |  |  |
| 020 | [[020_2015_Clima_hfox-taox-tailing]] | research | ✓ |  |  |  |  |  |  |  |  |  |  |
| 021 | [[021_2017_Lin_tao-hfox-retention-model]] | research | ✓ |  |  | ✓ |  |  |  |  |  |  |  |
| !022 | [[022_2025_Ielmini_rram-applications-requirements]] | review | ✓ |  |  | ✓ |  |  |  | ✓ |  | ✓ |  |
| 023 | [[023_2026_Lu_rram-cim-devices-arrays]] | review | ✓ |  |  |  |  | ✓ |  |  |  |  |  |
| 024 | [[024_2021_He_relaxation-multilevel-imc]] | research | ✓ |  |  |  |  |  |  |  |  |  |  |
| !025 | [[025_2014_Kamiya_rram-switching-modeling]] | book-chapter |  |  |  |  |  |  |  |  |  |  |  |

<!-- AUTO-TABLE END -->

## 번호 없는 PDF

<!-- AUTO-UNNUMBERED START -->
_자동 생성: 2026-12-06 18:47 (sync_papers.py)_

번호 없는 PDF 36개. 분석할 PDF는 이름 앞에 `!`를 붙이고 스크립트를 실행하면 번호가 붙어요.

| 폴더 | 파일 |
|---|---|
| 10_research | `000_2025_Ashery_ag-al-sio2-heterostructure.pdf` |
| 20_review | `000_2013_Panda_zro2-thin-films.pdf` |
| 20_review | `000_2014_Acharyya_tio2-rram-reliability.pdf` |
| 20_review | `000_2014_Pan_rram-materials-mechanisms.pdf` |
| 20_review | `000_2015_Lim_vcm-conduction-mechanism.pdf` |
| 20_review | `000_2015_Zhu_rram-materials-issues.pdf` |
| 20_review | `000_2016_Chang_resistance-random-access-memory.pdf` |
| 20_review | `000_2019_Wang_mott-transition-rram.pdf` |
| 20_review | `000_2022_Wei_rram-cim-circuit-macro.pdf` |
| 20_review | `000_2023_Patil_binary-metal-oxide-rram.pdf` |
| 20_review | `000_2023_Wang_rram-cim-architecture.pdf` |
| 20_review | `000_2024_Yadav_tmo-rram-overview.pdf` |
| 20_review | `000_2024_Zahoor_rram-applications-overview.pdf` |
| 20_review | `000_2025_Shaikh_rram-materials-geometry.pdf` |
| 20_review | `000_2025_Shin_rram-material-platforms.pdf` |
| 20_review | `000_2025_Sun_rram-ann-neuromorphic.pdf` |
| 20_review | `000_2026_Cipollini_memristive-mechanisms-models.pdf` |
| 20_review | `000_2026_Zahoor_rram-trng.pdf` |
| 30_book-chapter | `000_2014_Bersuker_metal-oxide-rram-technology.pdf` |
| 30_book-chapter | `000_2018_Rocha_nonvolatile-memories.pdf` |
| 30_book-chapter | `000_2019_Bersuker_metal-oxide-rram-operation.pdf` |
| 30_book-chapter | `000_2019_Ielmini_neuromorphic-computing-rram.pdf` |
| 30_book-chapter | `000_2019_Midya_rram-memristor-computing.pdf` |
| 30_book-chapter | `000_2019_Molas_oxide-cbram-computing.pdf` |
| 30_book-chapter | `000_2020_Brivio_resistive-switching-memories.pdf` |
| 30_book-chapter | `000_2020_Shi_rram-characteristics-mechanisms.pdf` |
| 30_book-chapter | `000_2020_Spiga_rram-brain-inspired-computing.pdf` |
| 30_book-chapter | `000_2022_Cappelletti_embedded-memory-solutions.pdf` |
| 30_book-chapter | `000_2022_Misra_tio2-resistive-switching.pdf` |
| 30_book-chapter | `000_2022_Molas_other-emerging-memories.pdf` |
| 30_book-chapter | `000_2022_Subina_metal-oxide-switching-applications.pdf` |
| 30_book-chapter | `000_2022_Wang_emerging-memories-neuromorphic.pdf` |
| 30_book-chapter | `000_2024_Xu_nanomaterials-resistive-memory.pdf` |
| 30_book-chapter | `000_2025_Mallick_metal-oxide-memristors.pdf` |
| 40_methods | `000_2012_JCGM_measurement-uncertainty-conformity.pdf` |
| 40_methods | `000_2014_Jiang_stanford-rram-verilog-a-guide.pdf` |

<!-- AUTO-UNNUMBERED END -->

## 관련 기록

- [[2026-12-06 paper_source 정리 로그]]
