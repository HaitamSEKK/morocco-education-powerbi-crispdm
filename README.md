<div align="center">
  <img src="./captures/banner_repo.svg" alt="Morocco Education & Socio-Economic BI — CRISP-DM Power BI Project" width="100%" />
</div>

<br/>

End-to-end **CRISP-DM** analytical study and version-controlled **Power BI Project (PBIP / TMDL)** quantifying the evolution of Morocco's education system and its territorial, gender, public-budget, and labor-market disparities over **2002–2025** *(continuous annual series **2018–2024**)*.

Built from official **Open Data Maroc** (`data.gov.ma`) publications across four public institutions: **MEF**, **HCP**, **MENPS**, and **MESRSI**.

---

## Executive Highlights (2018–2024)

| Domain | Key Indicator | 2018 / 2019 | 2024 | Trend |
| :--- | :--- | :---: | :---: | :---: |
| **Preschool** | Modern preschool share | 37.26% *(2018)* | **86.85%** | `+49.59 pts` |
| **Higher Education** | University student enrollment | 820,430 *(2018)* | **1,241,032** | `+51.3%` |
| **Lower Secondary** | Middle-school enrollment | 1,694,501 *(2018)* | **2,153,931** | `+27.1%` |
| **Public Budget** | Realized MEN global budget | 58,552 M MAD | **92,542 M MAD** | `+58.1%` (`29.24%` of State budget) |
| **Supervision** | Student-to-teacher ratio (public primary) | 27.72 *(2018)* | **25.63** | `-2.09 pts` |
| **Literacy** | Illiteracy rate (ages 15+, National) | 35.9% *(2019)* | **27.9%** | `-8.0 pts` *(F/M parity: `1.88`)* |
| **Labor Market** | Urban higher-education unemployment | 22.6% *(2018)* | **25.3%** | **`3.4×`** urban non-graduates (`7.4%`) |

> **Full 8-page analytical write-up:** [Rapport_Projet_PowerBI_Education_Maroc.pdf](./Rapport_Projet_PowerBI_Education_Maroc.pdf)

---

## Architecture & Semantic Model (Star Schema)

The semantic model is authored in **TMDL** (`Dashboard_Education_Maroc.SemanticModel/`) around a single long-format fact table linked via `*:1` single-direction relationships to three conformed dimensions.

<div align="center">
  <img src="./captures/schema_etoile.png" alt="Power BI Star Schema — Fait_Indicateurs_Education & 3 Dimensions" width="90%" />
</div>

### Data Quality Audit & Table Volumes

| Table | Role | Rows | Columns | Primary Key | Integrity Check |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `Fait_Indicateurs_Education` | Fact table | 334 | 7 | `Fait_ID` | **0 nulls, 0 duplicates** on `(Annee_ID, Indicateur_ID, Segment_ID)` |
| `Dim_Temps` | Time dimension | 14 | 5 | `Annee_ID` | 2002–2025 *(continuous 2018–2024 + strategic periods)* |
| `Dim_Indicateur` | Indicator catalog | 31 | 10 | `Indicateur_ID` | 7 domains, 31 unique indicators, units & methodological notes |
| `Dim_Segment` | Demographic axis | 11 | 6 | `Segment_ID` | 4 disparity axes *(National, Urban/Rural, Gender, Degree)* |

### Power Query M ETL Pipeline (8 Reproducible Steps)
1. UTF-8 (`65001`) CSV ingestion via parameterized `DataFolder` expression (`expressions.tmdl`).
2. Header promotion and whitespace/control-character sanitization (`Text.Clean`, `Text.Trim`).
3. Explicit locale-safe typing (`Int64`, decimal `"en-US"`, text).
4. Uppercase key normalization (`Indicateur_ID`, `Segment_ID`) to guarantee referential integrity.
5. Null/error filtering and strict deduplication on natural grain `(Annee_ID, Indicateur_ID, Segment_ID)`.
6. Deterministic ascending sorting for clean auditability and TMDL diffs.

---

## DAX Measures Catalog (11 Measures · 4 Display Folders)

| Folder | Measure | Analytical Purpose |
| :--- | :--- | :--- |
| **1. Base Measures** | `Valeur Indicateur`, `Valeur N-1`, `Variation Annuelle (pts)` | Current value, dynamic YoY lookup, and guarded annual delta *(returns blank on isolated historical years 2002/2004/2014 to avoid misleading jumps)* |
| **2. Equity** | `Ecart Urbain Rural`, `Indice Parite F_H` | Territorial gap (`Urban - Rural`) and Female/Male parity ratio (`1.00 = parity`) |
| **3. Finance & Staffing** | `Budget Global MEN (M DH)`, `Part Budget Etat (%)`, `Ratio Eleves Enseignant Primaire` | National education expenditure, state-budget share, and public primary classroom load |
| **4. Labor Insertion** | `Chomage Urbain Superieur (%)`, `Chomage Urbain Sans Diplome (%)`, `Chomage Rural Diplomes (%)` | Graduate vs. non-graduate unemployment across urban and rural segments (`IND_27`) |

---

## 5-Page Executive Power BI Dashboard

### Page 1 — Synthèse Nationale
*National KPI cards (`Valeur`, `N-1`, `Variation`), multi-domain filters, and decoupled historical trend curve (2002–2024).*
<div align="center">
  <img src="./captures/page1_synthese_nationale.png" alt="Page 1 — Synthèse Nationale" width="92%" />
</div>

### Page 2 — Équité Territoriale & Genre
*Urban vs. Rural graduate unemployment spread (`+3.30 pts` in 2024) and Female vs. Male illiteracy parity (`1.88` on 15+ series).*
<div align="center">
  <img src="./captures/page2_equite_territoriale_genre.png" alt="Page 2 — Équité Territoriale & Genre" width="92%" />
</div>

### Page 3 — Explorateur Détaillé
*Full 31-indicator analytical matrix grouped by domain and strategic period (Historical, Pre-COVID, COVID-19, Post-COVID & Reform), with subtotals disabled to avoid cross-unit aggregation.*
<div align="center">
  <img src="./captures/page3_explorateur_detaille.png" alt="Page 3 — Explorateur Détaillé" width="92%" />
</div>

### Page 4 — Financement & Encadrement
*MEN budget trajectory (`92.54 B MAD` / `29.24%` of State budget in 2024) paired with public student-to-teacher ratios across cycles.*
<div align="center">
  <img src="./captures/page4_financement_encadrement.png" alt="Page 4 — Financement & Encadrement" width="92%" />
</div>

### Page 5 — Chômage par Diplôme & Milieu
*Education-to-employment mismatch across all 6 `Urban/Rural × Degree` segments (HCP 2018–2024).*
<div align="center">
  <img src="./captures/page5_chomage_diplome.png" alt="Page 5 — Chômage par Diplôme & Milieu" width="92%" />
</div>

---

## Critical Data Audit & Methodological Limits

Rigorous interpretation of official statistics requires flagging four documented caveats identified during the audit:
- **Gross primary enrollment > 100%** (`111.6%` in 2024, `123.6%` for girls): reflects late entries and grade repetitions within the 6–11 age reference bracket.
- **Asymmetric Urban/Rural coverage:** no single indicator publishes both global Urban and Rural aggregates simultaneously; territorial comparisons therefore rely on the complete Urban vs. Rural graduate unemployment cross-tabulation (`IND_27`).
- **2023/2024 university faculty discontinuity:** the apparent dip in permanent university staff stems from an accounting reclassification in the 2025 edition rather than a real headcount drop.
- **Illiteracy series overlap (2019–2021):** the `15+` (revised with RGPH 2024) and legacy `10+` series coincide on 2019–2021 and are analyzed separately by horizon.

---

## Repository Structure

```text
morocco-education-powerbi-crispdm/
├── Dashboard_Education_Maroc.pbip                    # Power BI Project entry point
├── Dashboard_Education_Maroc.SemanticModel/          # TMDL tables, DAX measures, M queries & relationships
├── Dashboard_Education_Maroc.Report/                 # 5-page report JSON definitions & custom theme
├── data/                                             # Cleaned CSV star-schema tables (UTF-8)
│   ├── Dim_Temps.csv
│   ├── Dim_Indicateur.csv
│   ├── Dim_Segment.csv
│   └── Fait_Indicateurs_Education.csv
├── captures/                                         # Dashboard screenshots, star-schema diagram & banner
├── Equipe8_Metadonnees_Education_Maroc.xlsx          # Full data dictionary & source metadata
├── Rapport_Projet_PowerBI_Education_Maroc.pdf        # 8-page CRISP-DM analytical report
└── README.md
```

---

## Opening the Project Locally (Power BI Desktop)

1. Clone this repository:
   ```bash
   git clone https://github.com/HaitamSEKK/morocco-education-powerbi-crispdm.git
   ```
2. Open `Dashboard_Education_Maroc.pbip` in **Power BI Desktop** *(with PBIP/TMDL preview features enabled)*.
3. Update the Power Query parameter **`DataFolder`** (`Transform Data → Edit Parameters`) to point to your local cloned `data\` directory *(ending with a trailing backslash `\`)*, then click **Refresh**.

---

## Authors

**Team 8 — Data Analysis Module (CRISP-DM)** · *École Centrale Casablanca (2025–2026)*  
- **Haitam Sekkouri** — [GitHub](https://github.com/HaitamSEKK) · [LinkedIn](https://www.linkedin.com/in/haitam-sekkouri)
- **Mohamed Amine Sabiri**
