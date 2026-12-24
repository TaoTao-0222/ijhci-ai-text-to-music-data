# Anonymized Survey Data for AI Text-to-Music Intention Study

This repository contains the de-identified respondent-level dataset supporting the manuscript:

**Attitude-Dependent Effects and Direct Inhibition: A Dual-Pathway Mechanism of Users’ Intention to Use AI Text-to-Music Tools**  
Prepared for submission to the *International Journal of Human–Computer Interaction* (IJHCI).

## Dataset overview

- **Valid sample size:** `N = 496` respondents. A total of 539 formal survey responses were collected; 43 responses were excluded based on predefined quality criteria (completion time shorter than 90 seconds, straight-line responding, or logical inconsistencies).
- **Measurement:** 7-point Likert items (1–7), measured with a context-specific reason-evaluation instrument and established scales for values (openness to new technology), attitude, and intention to use.
- **Reason dimensions (8 factors):**
  - Reasons for use: F1 Perceived usefulness, F2 Perceived ease of use, F3 Performance expectancy, F4 Social incentives.
  - Reasons against use: F5 Quality defects, F6 Usage barriers, F7 Safety risks, F8 Identity anxiety.
- **Ethics approval:** Ethics Review Committee of the School of Cultural Industries, Nanjing University of the Arts (Approval No. NUASCI-E-2026-002). All participants provided informed consent.

## Files

| File | Description |
|---|---|
| `data.xlsx` | Anonymized dataset (`Sheet2`, 496 respondent rows × 67 columns). |
| `codebook.csv` | Variable dictionary mapping original column headers to short variable codes, factor assignments, English item wording (matching the manuscript appendices), and scale notes. |

## Variable naming notes

- Original Chinese survey headers are preserved in `data.xlsx`; use `codebook.csv` for English labels and short variable codes.
- Item codes `Q7`–`Q51` retain their original numbering so items can be traced directly to the manuscript tables and factor analysis results. Items Q13, Q26, Q32, and Q41 were removed during content review, and Q1–Q6 (demographic questions) are not included in this file.
- Mean columns (`因子1均值`–`因子8均值`, `V价值观均值`, `AT态度均值`, `ITU使用意愿均值`) are arithmetic means of the corresponding scale items (short codes in `codebook.csv`, e.g., `F1_mean`, `V_mean`, `AT_mean`, `ITU_mean`).

## Privacy and de-identification

Before deposit, the survey metadata column containing respondent IP addresses and geographic suffixes (`来自IP`) and 11 empty trailing columns were removed. Respondent names, contact details, and demographic items are not present in this dataset. All scale item responses and computed scale values are identical to those used in the manuscript analyses.

## Terms of use

If this repository is made public as the data availability link for the article, adding an explicit open-data license (such as CC BY 4.0 or CC0) is recommended.
