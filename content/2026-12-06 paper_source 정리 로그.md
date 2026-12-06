---
created: 2026-12-06 18:01
source: claude
model: claude-opus-5-5
topic: rram
status: unread
summary: "paper_source 폴더 재구성(종류별 폴더, NNN 번호 파일명, 우선 분석 ! 표시)의 이동·이름 변경 기록과 되돌리기 명령"
summary_date: 2026-12-06
tags:
  - paper-tracker
  - file-organization
updated: 2026-12-06 19:16
---

## paper_source 정리 로그

- 실행 시각: 2026-12-06 18:01
- 대상: `C:\obsidian-vault-nb\paper_source`
- 규칙: 종류별 폴더(10_research, 20_review, 30_book-chapter, 40_methods), 파일명 `NNN_연도_제1저자_핵심어.pdf`, 우선 분석은 앞에 `!`
- 번호: 기존 wiki 번호(001~024)를 그대로 쓰고, 새 논문은 025부터 붙임. 022(Ielmini 2025), 023(Lu 2026)은 wiki 번호를 유지함
- 우선 분석(`!`): 루트에 있던 두 파일. 022 Ielmini 2025는 리뷰, 025 Kamiya 2014는 책 chapter라 30_book-chapter로 감
- 중복 파일 2개는 지우지 않고 `90_archive/duplicates`로 옮김 (025 Kamiya와 같은 내용, 059 Lim과 바이트까지 같은 파일)
- ScienceDirect zip 2개, `_claude_api_out` 작업 폴더는 `90_archive`로 옮김. `_claude_api_out` 안의 스크립트는 예전 폴더 기준 경로라 다시 실행하려면 경로를 고쳐야 함
- wiki 폴더(`home-llm-wiki/10. Raw Sources/12. Papers`)의 001~024 PDF는 wiki 스크립트가 쓰므로 옮기지 않음

## 이동 목록 (원래 경로 → 새 경로)

| 원래 경로 | 새 경로 |
|---|---|
| `2025-Ielmini-ResistiveSwitchingRandom-AccessMemory(RRAM)-ApplicationsAndRequirementsForMemoryAndComputing.pdf` | `20_review\!022_2025_Ielmini_rram-applications-requirements.pdf` |
| `2014-Modeling of resistive random access memory (RRAM) switching mechanisms and memory structures.pdf` | `30_book-chapter\!025_2014_Kamiya_rram-switching-modeling.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\10 - Metal oxide memristors.pdf` | `30_book-chapter\026_2025_Mallick_metal-oxide-memristors.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\14---Nonvolatile-memori_2018_Magnetic--Ferroelectric--and-Multiferroic-Metal.pdf` | `30_book-chapter\027_2018_Rocha_nonvolatile-memories.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\14---RRAM-memristor-for-com_2019_Advances-in-Non-Volatile-Memory-and-Storage.pdf` | `30_book-chapter\028_2019_Midya_rram-memristor-computing.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\16---Neuromorphic-computing-with-resist_2019_Advances-in-Non-Volatile-Memory.pdf` | `30_book-chapter\029_2019_Ielmini_neuromorphic-computing-rram.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\16-Resistive switching characteristics of TiO2 thin films for nonvolatile memory applications.pdf` | `30_book-chapter\030_2022_Misra_tio2-resistive-switching.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\2---Characteristics-and-mechanis_2020_Photo-Electroactive-Nonvolatile-Memori.pdf` | `30_book-chapter\031_2020_Shi_rram-characteristics-mechanisms.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\2---Metal-oxide-resistive-random-access-memory--_2019_Advances-in-Non-Volati.pdf` | `30_book-chapter\032_2019_Bersuker_metal-oxide-rram-operation.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\6 - Embedded memory solutions-Charge storage based, resistive and magnetic.pdf` | `30_book-chapter\033_2022_Cappelletti_embedded-memory-solutions.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\9---Advances-in-oxide-based-conductive-bridge_2019_Advances-in-Non-Volatile-.pdf` | `30_book-chapter\034_2019_Molas_oxide-cbram-computing.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\9-Other emerging memories.pdf` | `30_book-chapter\035_2022_Molas_other-emerging-memories.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\9_Metal oxide resistive random access memory (RRAM) technology.pdf` | `30_book-chapter\036_2014_Bersuker_metal-oxide-rram-technology.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\Chapter 12-Resistive switching in metal oxides for various applications.pdf` | `30_book-chapter\037_2022_Subina_metal-oxide-switching-applications.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\Chapter 13-Emerging memories and their applications in neuromorphic computing.pdf` | `30_book-chapter\038_2022_Wang_emerging-memories-neuromorphic.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\Chapter 3 - Nanomaterials in nonvolatile resistive memory devices.pdf` | `30_book-chapter\039_2024_Xu_nanomaterials-resistive-memory.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\Chapter-1---Role-of-resistive-memory-device_2020_Memristive-Devices-for-Brai.pdf` | `30_book-chapter\040_2020_Spiga_rram-brain-inspired-computing.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\Chapter-2---Resistive-switching-m_2020_Memristive-Devices-for-Brain-Inspired.pdf` | `30_book-chapter\041_2020_Brivio_resistive-switching-memories.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\RRAM-based-computing-in-memory--Devices--arrays--c_2026_Journal-of-Systems-A.pdf` | `20_review\023_2026_Lu_rram-cim-devices-arrays.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\2023-Research progress in architecture and application of RRAM with computing-in-memory.pdf` | `20_review\042_2023_Wang_rram-cim-architecture.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\2024-An overview of critical applications of resistive random access memory.pdf` | `20_review\043_2024_Zahoor_rram-applications-overview.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\2026-Introduction to Memristive Mechanisms and Models.pdf` | `20_review\044_2026_Cipollini_memristive-mechanisms-models.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\A-comprehensive-study-on-resistive-random-access-me_2026_Computers-and-Elect.pdf` | `20_review\045_2026_Zahoor_rram-trng.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\A-journey-towards-reliability-improvement-of-TiO2-based_2014_Microelectronic.pdf` | `20_review\046_2014_Acharyya_tio2-rram-reliability.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\An-overview-of-materials-issues-in-resistive-random-a_2015_Journal-of-Materi.pdf` | `20_review\047_2015_Zhu_rram-materials-issues.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Binary-metal-oxide-based-resistive-switching-memory_2023_Materials-Today-Com.pdf` | `20_review\048_2023_Patil_binary-metal-oxide-rram.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Growth--dielectric-properties--and-memory-device-applicatio_2013_Thin-Solid-.pdf` | `20_review\049_2013_Panda_zro2-thin-films.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Interfacial-engineering-and-dielectric-tunability-in-Ag-Al-S_2025_Physica-B-.pdf` | `10_research\050_2025_Ashery_ag-al-sio2-heterostructure.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Mott-transition-based-RRAM_2019_Materials-Today.pdf` | `20_review\051_2019_Wang_mott-transition-rram.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Recent-advances-in-resistive-switching-memory-devi_2025_Journal-of-Science--.pdf` | `20_review\052_2025_Shin_rram-material-platforms.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Recent-progress-in-resistive-random-access-memori_2014_Materials-Science-and.pdf` | `20_review\053_2014_Pan_rram-materials-mechanisms.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Resistance-random-access-memory_2016_Materials-Today.pdf` | `20_review\054_2016_Chang_resistance-random-access-memory.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Resistive-random-access-memory-based-artificial-neural-network_2025_Material.pdf` | `20_review\055_2025_Sun_rram-ann-neuromorphic.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\The-critical-role-of-materials-and-device-geometry-on-per_2025_Materials-Tod.pdf` | `20_review\056_2025_Shaikh_rram-materials-geometry.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Transition-metal-oxide-based-resistive-random-acces_2024_Journal-of-Science-.pdf` | `20_review\057_2024_Yadav_tmo-rram-overview.pdf` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Trends-and-challenges-in-the-circuit-and-macro-of-RRAM-based-comput_2022_Chi.pdf` | `20_review\058_2022_Wei_rram-cim-circuit-macro.pdf` |
| `book 1\Conduction_Mechanism_of_Valence_Change_Resistive_S.pdf` | `20_review\059_2015_Lim_vcm-conduction-mechanism.pdf` |
| `model - Stanford University Resistive-Switching Random Access Memory (RRAM) Verilog-A Model 1.0.0\Stanford_RRAM_Model_Quick_User_Guide_NEEDS.pdf` | `40_methods\060_2014_Jiang_stanford-rram-verilog-a-guide.pdf` |
| `statistics\JCGM_106_2012_E_Evaluation of measurement data — The role of measurement uncertainty in conformity assessment.pdf` | `40_methods\061_2012_JCGM_measurement-uncertainty-conformity.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\8---Modeling-of-resistive-random-access-memor_2014_Advances-in-Non-volatile-.pdf` | `90_archive\duplicates\025_dup_8---Modeling-of-resistive-random-access-memor_2014.pdf` |
| `book 1\review 개인 리뷰 electronics-04-00586.pdf` | `90_archive\duplicates\059_dup_review 개인 리뷰 electronics-04-00586.pdf` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\ScienceDirect_articles_08Nov2026_11-45-03.542.zip` | `90_archive\sciencedirect-zips\ScienceDirect_articles_08Nov2026_11-45-03.542.zip` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\ScienceDirect_articles_08Nov2026_12-15-05.180.zip` | `90_archive\sciencedirect-zips\ScienceDirect_articles_08Nov2026_12-15-05.180.zip` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\_claude_api_out` | `90_archive\_claude_api_out` |
| `model - Stanford University Resistive-Switching Random Access Memory (RRAM) Verilog-A Model 1.0.0` | `40_methods\060_stanford-rram-model-files` |
| `01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\` | `(빈 폴더 삭제)` |
| `02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\` | `(빈 폴더 삭제)` |
| `book 1\` | `(빈 폴더 삭제)` |
| `statistics\` | `(빈 폴더 삭제)` |
| `rram_paper\` | `(빈 폴더 삭제)` |

## 되돌리기

PowerShell에서 아래를 실행하면 원래 위치로 돌아가요. 첫 줄이 지운 빈 폴더를 다시 만들어요.

```powershell
$R = 'C:\obsidian-vault-nb\paper_source'
'01_ScienceDirect_articles_08Nov2026_11-45-03.542_review','02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch','book 1','statistics','rram_paper' | % { New-Item -ItemType Directory -Force "$R\$_" | Out-Null }
Move-Item -LiteralPath "$R\40_methods\060_stanford-rram-model-files" -Destination "$R\model - Stanford University Resistive-Switching Random Access Memory (RRAM) Verilog-A Model 1.0.0"
Move-Item -LiteralPath "$R\90_archive\_claude_api_out" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\_claude_api_out"
Move-Item -LiteralPath "$R\90_archive\sciencedirect-zips\ScienceDirect_articles_08Nov2026_12-15-05.180.zip" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\ScienceDirect_articles_08Nov2026_12-15-05.180.zip"
Move-Item -LiteralPath "$R\90_archive\sciencedirect-zips\ScienceDirect_articles_08Nov2026_11-45-03.542.zip" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\ScienceDirect_articles_08Nov2026_11-45-03.542.zip"
Move-Item -LiteralPath "$R\90_archive\duplicates\059_dup_review 개인 리뷰 electronics-04-00586.pdf" -Destination "$R\book 1\review 개인 리뷰 electronics-04-00586.pdf"
Move-Item -LiteralPath "$R\90_archive\duplicates\025_dup_8---Modeling-of-resistive-random-access-memor_2014.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\8---Modeling-of-resistive-random-access-memor_2014_Advances-in-Non-volatile-.pdf"
Move-Item -LiteralPath "$R\40_methods\061_2012_JCGM_measurement-uncertainty-conformity.pdf" -Destination "$R\statistics\JCGM_106_2012_E_Evaluation of measurement data — The role of measurement uncertainty in conformity assessment.pdf"
Move-Item -LiteralPath "$R\40_methods\060_2014_Jiang_stanford-rram-verilog-a-guide.pdf" -Destination "$R\model - Stanford University Resistive-Switching Random Access Memory (RRAM) Verilog-A Model 1.0.0\Stanford_RRAM_Model_Quick_User_Guide_NEEDS.pdf"
Move-Item -LiteralPath "$R\20_review\059_2015_Lim_vcm-conduction-mechanism.pdf" -Destination "$R\book 1\Conduction_Mechanism_of_Valence_Change_Resistive_S.pdf"
Move-Item -LiteralPath "$R\20_review\058_2022_Wei_rram-cim-circuit-macro.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Trends-and-challenges-in-the-circuit-and-macro-of-RRAM-based-comput_2022_Chi.pdf"
Move-Item -LiteralPath "$R\20_review\057_2024_Yadav_tmo-rram-overview.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Transition-metal-oxide-based-resistive-random-acces_2024_Journal-of-Science-.pdf"
Move-Item -LiteralPath "$R\20_review\056_2025_Shaikh_rram-materials-geometry.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\The-critical-role-of-materials-and-device-geometry-on-per_2025_Materials-Tod.pdf"
Move-Item -LiteralPath "$R\20_review\055_2025_Sun_rram-ann-neuromorphic.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Resistive-random-access-memory-based-artificial-neural-network_2025_Material.pdf"
Move-Item -LiteralPath "$R\20_review\054_2016_Chang_resistance-random-access-memory.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Resistance-random-access-memory_2016_Materials-Today.pdf"
Move-Item -LiteralPath "$R\20_review\053_2014_Pan_rram-materials-mechanisms.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Recent-progress-in-resistive-random-access-memori_2014_Materials-Science-and.pdf"
Move-Item -LiteralPath "$R\20_review\052_2025_Shin_rram-material-platforms.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Recent-advances-in-resistive-switching-memory-devi_2025_Journal-of-Science--.pdf"
Move-Item -LiteralPath "$R\20_review\051_2019_Wang_mott-transition-rram.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Mott-transition-based-RRAM_2019_Materials-Today.pdf"
Move-Item -LiteralPath "$R\10_research\050_2025_Ashery_ag-al-sio2-heterostructure.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Interfacial-engineering-and-dielectric-tunability-in-Ag-Al-S_2025_Physica-B-.pdf"
Move-Item -LiteralPath "$R\20_review\049_2013_Panda_zro2-thin-films.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Growth--dielectric-properties--and-memory-device-applicatio_2013_Thin-Solid-.pdf"
Move-Item -LiteralPath "$R\20_review\048_2023_Patil_binary-metal-oxide-rram.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\Binary-metal-oxide-based-resistive-switching-memory_2023_Materials-Today-Com.pdf"
Move-Item -LiteralPath "$R\20_review\047_2015_Zhu_rram-materials-issues.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\An-overview-of-materials-issues-in-resistive-random-a_2015_Journal-of-Materi.pdf"
Move-Item -LiteralPath "$R\20_review\046_2014_Acharyya_tio2-rram-reliability.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\A-journey-towards-reliability-improvement-of-TiO2-based_2014_Microelectronic.pdf"
Move-Item -LiteralPath "$R\20_review\045_2026_Zahoor_rram-trng.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\A-comprehensive-study-on-resistive-random-access-me_2026_Computers-and-Elect.pdf"
Move-Item -LiteralPath "$R\20_review\044_2026_Cipollini_memristive-mechanisms-models.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\2026-Introduction to Memristive Mechanisms and Models.pdf"
Move-Item -LiteralPath "$R\20_review\043_2024_Zahoor_rram-applications-overview.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\2024-An overview of critical applications of resistive random access memory.pdf"
Move-Item -LiteralPath "$R\20_review\042_2023_Wang_rram-cim-architecture.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\2023-Research progress in architecture and application of RRAM with computing-in-memory.pdf"
Move-Item -LiteralPath "$R\20_review\023_2026_Lu_rram-cim-devices-arrays.pdf" -Destination "$R\02_ScienceDirect_articles_08Nov2026_12-15-05.180_book_ch\RRAM-based-computing-in-memory--Devices--arrays--c_2026_Journal-of-Systems-A.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\041_2020_Brivio_resistive-switching-memories.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\Chapter-2---Resistive-switching-m_2020_Memristive-Devices-for-Brain-Inspired.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\040_2020_Spiga_rram-brain-inspired-computing.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\Chapter-1---Role-of-resistive-memory-device_2020_Memristive-Devices-for-Brai.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\039_2024_Xu_nanomaterials-resistive-memory.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\Chapter 3 - Nanomaterials in nonvolatile resistive memory devices.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\038_2022_Wang_emerging-memories-neuromorphic.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\Chapter 13-Emerging memories and their applications in neuromorphic computing.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\037_2022_Subina_metal-oxide-switching-applications.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\Chapter 12-Resistive switching in metal oxides for various applications.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\036_2014_Bersuker_metal-oxide-rram-technology.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\9_Metal oxide resistive random access memory (RRAM) technology.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\035_2022_Molas_other-emerging-memories.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\9-Other emerging memories.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\034_2019_Molas_oxide-cbram-computing.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\9---Advances-in-oxide-based-conductive-bridge_2019_Advances-in-Non-Volatile-.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\033_2022_Cappelletti_embedded-memory-solutions.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\6 - Embedded memory solutions-Charge storage based, resistive and magnetic.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\032_2019_Bersuker_metal-oxide-rram-operation.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\2---Metal-oxide-resistive-random-access-memory--_2019_Advances-in-Non-Volati.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\031_2020_Shi_rram-characteristics-mechanisms.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\2---Characteristics-and-mechanis_2020_Photo-Electroactive-Nonvolatile-Memori.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\030_2022_Misra_tio2-resistive-switching.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\16-Resistive switching characteristics of TiO2 thin films for nonvolatile memory applications.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\029_2019_Ielmini_neuromorphic-computing-rram.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\16---Neuromorphic-computing-with-resist_2019_Advances-in-Non-Volatile-Memory.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\028_2019_Midya_rram-memristor-computing.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\14---RRAM-memristor-for-com_2019_Advances-in-Non-Volatile-Memory-and-Storage.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\027_2018_Rocha_nonvolatile-memories.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\14---Nonvolatile-memori_2018_Magnetic--Ferroelectric--and-Multiferroic-Metal.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\026_2025_Mallick_metal-oxide-memristors.pdf" -Destination "$R\01_ScienceDirect_articles_08Nov2026_11-45-03.542_review\10 - Metal oxide memristors.pdf"
Move-Item -LiteralPath "$R\30_book-chapter\!025_2014_Kamiya_rram-switching-modeling.pdf" -Destination "$R\2014-Modeling of resistive random access memory (RRAM) switching mechanisms and memory structures.pdf"
Move-Item -LiteralPath "$R\20_review\!022_2025_Ielmini_rram-applications-requirements.pdf" -Destination "$R\2025-Ielmini-ResistiveSwitchingRandom-AccessMemory(RRAM)-ApplicationsAndRequirementsForMemoryAndComputing.pdf"
```

## 원문 md와 figure 이동 (2026-12-06)

claude science 결과 중 영어 원문 md와 figure 폴더를 논문별 폴더로 옮겼어요. 정리 노트(논문 정리 md)는 결과물이라 `paper_claude/results_claude_science`에 그대로 두었어요.

| 번호 | 새 위치 (00_논문_현황/sources/) | 옮긴 것 |
|---|---|---|
| 009 | 009_2015_Ambrogio_hfo2-retention-statistics | 원문 md, 009_outputs/009_figs → 009_figs |
| 016 | 016_2021_Chih_envm-design-challenges | 원문 md, 016_outputs/016_figs → 016_figs |
| 023 | 023_2026_Lu_rram-cim-devices-arrays | 원문 md, 023_figs |

- 원문 md와 정리 md의 그림 임베드는 `![[NNN_figs/figK.png|Fig. K]]` 형식으로 바꿨어요. 원래 `![Fig. 1](009_figs/fig1.png)` 같은 상대 경로였고, 016 정리 노트는 폴더 없이 `fig1.png`만 적혀 있었어요.
- 고치기 전 노트 6개의 사본: `C:\obsidian-vault-nb\paper_source\90_archive\vault_note_backup_2026-12-06`
- 논문 노트(009, 016, 023)에 `source_md`, `source_figs` 필드를 넣었어요.

## 번호 규칙 변경 (2026-12-06)

번호는 분석했거나 분석할 논문에만 붙이기로 해서, 분석 기록이 없고 우선(!)도 아닌 026~061 PDF 36개를 `000_` 으로 바꿨어요. 이 번호들은 오늘 붙였다가 바로 거둔 것이라 다른 곳에서 쓰인 적이 없어요. 남은 번호는 001~025이고, 다음 번호는 026이에요. 지운 논문 노트 36개의 사본은 `paper_source\90_archive\vault_note_backup_2026-12-06\renumbered_notes` 에 있어요.

| 원래 이름 | 새 이름 |
|---|---|
| `10_research\050_2025_Ashery_ag-al-sio2-heterostructure.pdf` | `10_research\000_2025_Ashery_ag-al-sio2-heterostructure.pdf` |
| `20_review\042_2023_Wang_rram-cim-architecture.pdf` | `20_review\000_2023_Wang_rram-cim-architecture.pdf` |
| `20_review\043_2024_Zahoor_rram-applications-overview.pdf` | `20_review\000_2024_Zahoor_rram-applications-overview.pdf` |
| `20_review\044_2026_Cipollini_memristive-mechanisms-models.pdf` | `20_review\000_2026_Cipollini_memristive-mechanisms-models.pdf` |
| `20_review\045_2026_Zahoor_rram-trng.pdf` | `20_review\000_2026_Zahoor_rram-trng.pdf` |
| `20_review\046_2014_Acharyya_tio2-rram-reliability.pdf` | `20_review\000_2014_Acharyya_tio2-rram-reliability.pdf` |
| `20_review\047_2015_Zhu_rram-materials-issues.pdf` | `20_review\000_2015_Zhu_rram-materials-issues.pdf` |
| `20_review\048_2023_Patil_binary-metal-oxide-rram.pdf` | `20_review\000_2023_Patil_binary-metal-oxide-rram.pdf` |
| `20_review\049_2013_Panda_zro2-thin-films.pdf` | `20_review\000_2013_Panda_zro2-thin-films.pdf` |
| `20_review\051_2019_Wang_mott-transition-rram.pdf` | `20_review\000_2019_Wang_mott-transition-rram.pdf` |
| `20_review\052_2025_Shin_rram-material-platforms.pdf` | `20_review\000_2025_Shin_rram-material-platforms.pdf` |
| `20_review\053_2014_Pan_rram-materials-mechanisms.pdf` | `20_review\000_2014_Pan_rram-materials-mechanisms.pdf` |
| `20_review\054_2016_Chang_resistance-random-access-memory.pdf` | `20_review\000_2016_Chang_resistance-random-access-memory.pdf` |
| `20_review\055_2025_Sun_rram-ann-neuromorphic.pdf` | `20_review\000_2025_Sun_rram-ann-neuromorphic.pdf` |
| `20_review\056_2025_Shaikh_rram-materials-geometry.pdf` | `20_review\000_2025_Shaikh_rram-materials-geometry.pdf` |
| `20_review\057_2024_Yadav_tmo-rram-overview.pdf` | `20_review\000_2024_Yadav_tmo-rram-overview.pdf` |
| `20_review\058_2022_Wei_rram-cim-circuit-macro.pdf` | `20_review\000_2022_Wei_rram-cim-circuit-macro.pdf` |
| `20_review\059_2015_Lim_vcm-conduction-mechanism.pdf` | `20_review\000_2015_Lim_vcm-conduction-mechanism.pdf` |
| `30_book-chapter\026_2025_Mallick_metal-oxide-memristors.pdf` | `30_book-chapter\000_2025_Mallick_metal-oxide-memristors.pdf` |
| `30_book-chapter\027_2018_Rocha_nonvolatile-memories.pdf` | `30_book-chapter\000_2018_Rocha_nonvolatile-memories.pdf` |
| `30_book-chapter\028_2019_Midya_rram-memristor-computing.pdf` | `30_book-chapter\000_2019_Midya_rram-memristor-computing.pdf` |
| `30_book-chapter\029_2019_Ielmini_neuromorphic-computing-rram.pdf` | `30_book-chapter\000_2019_Ielmini_neuromorphic-computing-rram.pdf` |
| `30_book-chapter\030_2022_Misra_tio2-resistive-switching.pdf` | `30_book-chapter\000_2022_Misra_tio2-resistive-switching.pdf` |
| `30_book-chapter\031_2020_Shi_rram-characteristics-mechanisms.pdf` | `30_book-chapter\000_2020_Shi_rram-characteristics-mechanisms.pdf` |
| `30_book-chapter\032_2019_Bersuker_metal-oxide-rram-operation.pdf` | `30_book-chapter\000_2019_Bersuker_metal-oxide-rram-operation.pdf` |
| `30_book-chapter\033_2022_Cappelletti_embedded-memory-solutions.pdf` | `30_book-chapter\000_2022_Cappelletti_embedded-memory-solutions.pdf` |
| `30_book-chapter\034_2019_Molas_oxide-cbram-computing.pdf` | `30_book-chapter\000_2019_Molas_oxide-cbram-computing.pdf` |
| `30_book-chapter\035_2022_Molas_other-emerging-memories.pdf` | `30_book-chapter\000_2022_Molas_other-emerging-memories.pdf` |
| `30_book-chapter\036_2014_Bersuker_metal-oxide-rram-technology.pdf` | `30_book-chapter\000_2014_Bersuker_metal-oxide-rram-technology.pdf` |
| `30_book-chapter\037_2022_Subina_metal-oxide-switching-applications.pdf` | `30_book-chapter\000_2022_Subina_metal-oxide-switching-applications.pdf` |
| `30_book-chapter\038_2022_Wang_emerging-memories-neuromorphic.pdf` | `30_book-chapter\000_2022_Wang_emerging-memories-neuromorphic.pdf` |
| `30_book-chapter\039_2024_Xu_nanomaterials-resistive-memory.pdf` | `30_book-chapter\000_2024_Xu_nanomaterials-resistive-memory.pdf` |
| `30_book-chapter\040_2020_Spiga_rram-brain-inspired-computing.pdf` | `30_book-chapter\000_2020_Spiga_rram-brain-inspired-computing.pdf` |
| `30_book-chapter\041_2020_Brivio_resistive-switching-memories.pdf` | `30_book-chapter\000_2020_Brivio_resistive-switching-memories.pdf` |
| `40_methods\060_2014_Jiang_stanford-rram-verilog-a-guide.pdf` | `40_methods\000_2014_Jiang_stanford-rram-verilog-a-guide.pdf` |
| `40_methods\061_2012_JCGM_measurement-uncertainty-conformity.pdf` | `40_methods\000_2012_JCGM_measurement-uncertainty-conformity.pdf` |

## figure 이름 변경 (2026-12-06)

009·016·023 figure를 `NNN_fig01.png` 규칙으로 바꿨어요. 예: `009_figs/fig1.png` → `009_figs/009_fig01.png`, `023_figs/table1.png` → `023_figs/023_tab01.png`, `diag_crossbar.svg` → `023_diag-crossbar.svg`, `leak_vs_rows.png` → `023_leak-vs-rows.png`. 원문 md 3개와 정리 md 3개의 임베드 96개를 같이 고쳤어요.
