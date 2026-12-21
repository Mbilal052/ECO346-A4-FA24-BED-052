# ECO346 Assignment 4 — Pakistan District Remittances (Fall 2026)

| Field | Value |
|---|---|
| **Student** | `FA24-BED-052` (Section B) |
| **Instructor** | Dr. Rafi Amir-ud-Din — ECO346, Data Visualization Techniques for Economists |
| **Focus District Formula** | `k = ((52 − 1) mod 126) + 1 = 52` |
| **Focus District** | **Lodhran** (`dist_code = 220`, Punjab (incl. Islamabad); `n = 161` households) |
| **Language** | Python (`code/a4.py`) |
| **Output Format** | Dark-palette, publication-grade SVG figures in `figures/` |

> **Data Integrity:** All input datasets are read **directly** from `https://raw.githubusercontent.com/rafi-amiruddin/DVTE/main/data/` with no local copies stored in this repository.  
> **Indicator Definition:** A household receives foreign remittances if `hh_inc_remit_for > 0`. Missing values (**19 of 19,556** households; **19,537 valid**) are excluded from every share. Survey weights: `hhweight`.

## Repository Structure

```text
ECO346-A4-FA24-BED-052/
├── code/
│   ├── a4.py                             # Full analysis & figure-generation script
│   └── a4_numbers.txt                    # Verified summary statistics from latest run
├── figures/
│   ├── q2_classification_comparison.svg  # Q2.2 Custom vs. Fisher–Jenks (same 5-color palette)
│   ├── q3_province_vs_district.svg       # Q3.2 Province vs. District (common continuous scale)
│   └── q5_redesign_dotplot.svg           # Q5 Sorted dot/lollipop plot of all 126 districts
└── README.md
```

## How to Reproduce

```bash
pip install pandas geopandas matplotlib pyogrio mapclassify shapely pyproj
python code/a4.py
```

Datasets fetched at runtime:
- `geo/pak_districts_pslm2019.gpkg` (133 polygons: 126 surveyed PSLM districts + 7 unsurveyed)
- `pslm_hh_subset.csv` (19,556 PSLM 2019–20 household records)
- `geo/pslm2019_district_codes.csv` (126 PSLM district codes in order)

---

## Q1. District Shares and the Join

Computed the survey-weighted share of households receiving foreign remittances (`hhweight`) and household count for all **126 PSLM districts**, then joined onto `pak_districts_pslm2019.gpkg` by `dist_code`:

| Metric | Result |
|---|---:|
| Map units receiving a value | **126 / 133** |
| Unsurveyed map units (gray, labeled `"Not surveyed"`) | **7** (GB, AJK, Panjgur, Jhal Magsi, Chagai, Zhob, Musakhel) |
| Districts with fewer than 50 households | **7** (all in Balochistan; all `0.0%`) |
| Districts with a share of exactly zero | **43** (83 positive) |

**The 7 small-sample districts (`n < 50` households):**

| `dist_code` | District | Province | Households (`n_hh`) | Valid | Positive | Weighted Share |
|---:|---|---|---:|---:|---:|---:|
| 401 | Awaran | Balochistan | 46 | 46 | 0 | 0.0% |
| 405 | Duki | Balochistan | 37 | 37 | 0 | 0.0% |
| 406 | Gwadar | Balochistan | 49 | 49 | 0 | 0.0% |
| 415 | Kohlu | Balochistan | 44 | 44 | 0 | 0.0% |
| 416 | Lasbela | Balochistan | 43 | 43 | 0 | 0.0% |
| 427 | Shaheed Sikandar Abad | Balochistan | 37 | 37 | 0 | 0.0% |
| 428 | Sherani | Balochistan | 26 | 26 | 0 | 0.0% |

---

## Q2. When Quantiles Break Down

### Q2.1 Five-Class Quantile Breaks

- **Upper bounds (%):** `[0.0000, 0.7712, 3.6191, 9.5697, 37.6833]`
- **Class counts:** `[43, 8, 25, 25, 25]`
- **What goes wrong and why:** A 5-class quantile scheme tries to place ~25 districts (`126 / 5 = 25.2`) in each class. Because **43 districts (34.1%)** are tied at **exactly `0.0%`**, the first quantile cutoff collapses onto `0.0%`. All 43 zeros pile into Class 1, starving Class 2 (`>0.00%–0.77%`) to only **8 districts (6.3%)**. Instead of balanced, informative bins, the bottom two classes become heavily skewed and visually misleading.

### Q2.2 Side-by-Side Comparison (Same 5-Color Palette)

Both maps use the **exact same 5-color dark sequential palette** (`#1d3557 → #1f6f8b → #2a9d8f → #e9a825 → #e04f3e`), show all 7 unsurveyed units in solid neutral gray labeled `"Not surveyed"`, mark all 7 `<50`-household districts with crisp white diamonds, and outline focus district **Lodhran (220)**.

| Scheme | Upper Break Values (%) | Class Counts |
|---|---|---|
| **Custom** (`0` own class + 4 FJ classes on `>0%`) | `[0.00, 4.16, 10.58, 21.32, 37.68]` | `[43, 38, 22, 15, 8]` |
| **Fisher–Jenks** (`k = 5`, all 126 districts) | `[2.75, 8.39, 15.84, 25.89, 37.68]` | `[71, 28, 16, 6, 5]` |

*(Exact unrounded breaks saved in `code/a4_numbers.txt`. Stata equivalent of Fisher–Jenks: `levels(5, kmeans)`.)*

![Classification comparison: Custom vs Fisher–Jenks on Pakistan districts](figures/q2_classification_comparison.svg)

### Q2.3 Defense of Custom Classification (≤80 words)

My scheme isolates exact zeros, separating the **43 districts** with no observed recipients from positive districts. Fisher–Jenks minimizes within-class variance but ignores the substantive zero boundary, lumping those 43 zeros with **28 positive districts** (0.5%–2.7%) in Class 1 (**71 total**). Keeping zero distinct prevents readers from equating small positive shares with none, while Fisher–Jenks above zero preserves data-driven breaks among positive districts.

---

## Q3. Province Against District

### Q3.1 Provincial Survey-Weighted Shares (Using `pslm_prov`; Islamabad Grouped with Punjab)

| `pslm_prov` | Province | Districts | Households | Valid | Weighted Share |
|---:|---|---:|---:|---:|---:|
| 1 | Khyber Pakhtunkhwa | 32 | 3,558 | 3,555 | **12.7%** (`12.6769%`) |
| 2 | Punjab (incl. Islamabad) | 37 | 9,597 | 9,588 | **5.6%** (`5.5953%`) |
| 3 | Sindh | 29 | 4,478 | 4,473 | **0.3%** (`0.2884%`) |
| 4 | Balochistan | 28 | 1,923 | 1,921 | **0.4%** (`0.3999%`) |

*(Islamabad individually is `7.3%`, `n = 165`, grouped into Punjab via `pslm_prov = 2`.)*

### Q3.2 Province vs. District Map (Common Continuous Color Scale)

![Province vs district foreign remittance receipt on common scale](figures/q3_province_vs_district.svg)

### Q3.3 What the Province Map Hides (≤80 words)

The province map hides sharp within-province inequality. Punjab's **5.6%** average misrepresents **Gujrat (29.1%)** and **Sialkot (15.8%)**, while masking low districts such as **Nankana Sahib (0.5%)**. In Khyber Pakhtunkhwa, **12.7%** conceals hotspots **Hangu (37.7%)**, **Kurram (36.1%)**, and **Swat (30.0%)** beside **Lakki Marwat (1.8%)**. Balochistan's **0.4%** average hides 22 of 28 zero districts while **Nushki reaches 2.3%** (1 of 52 households).

---

## Q4. Focus District: Lodhran (`dist_code = 220`)

### Q4.1 Verified Numbers

| Metric | Value |
|---|---|
| District | **Lodhran** (`dist_code = 220`, Punjab incl. Islamabad) |
| Weighted share receiving foreign remittances | **3.6%** (`3.619116%`) |
| Households in file (`n_hh`) | **161** (`161` valid, `0` missing, `6` positive) |
| Fisher–Jenks class (`1` = lowest) | **2** (`2.75% – 8.39%`, `n = 28`) |
| Custom class (`0` = exact zero) | **1** (`>0.00% – 4.16%`, `n = 38`) |

### Q4.2 Does a Share of Zero Mean No Household Receives Foreign Remittances? (≤80 words)

No. A share of zero means that no sampled household in that district reported a positive `hh_inc_remit_for`; it is not proof that nobody receives money from abroad. Sampling variability, non-response and under-reporting can hide real receipts, especially in the seven small-sample Balochistan districts. For Lodhran the share is **3.6%** (**6 positives among 161 households**), so receipt is clearly present but uncommon. The estimate describes the surveyed sample, not a district-wide certainty.

---

## Q5. Critique and Redesign

### Three Weaknesses of the Fisher–Jenks Map (Chapter 7 Checklist)

1. **Classification obscures a critical threshold:** Fisher–Jenks merges all **43 exact-zero districts** with **28 positive districts** (up to 2.75%) into a single bottom class (`n = 71`), erasing the distinction between *none observed* and *some observed*.
2. **Sample-size reliability is only coarsely flagged:** The choropleth marks the seven Balochistan districts with **fewer than 50 households** (e.g., Sherani `n = 26`, Duki and Shaheed Sikandar Abad `n = 37`) with a binary white diamond, rather than encoding exact sample size `n` for all 126 districts—so moderately small samples still look visually identical to large ones like **Lahore (`n = 706`)** and **Faisalabad (`n = 597`)**.
3. **Area bias and loss of exact precision:** Vast, sparsely populated Balochistan districts dominate map area while compact high-remittance KP and northern Punjab districts shrink visually; discrete class colors also hide exact values and wide within-class spread (e.g., Hangu 37.7% vs. Lower Dir 27.8% both fall in Class 5).

### Redesigned Figure: Sorted Dot / Lollipop Plot of All 126 Districts

![Redesign dot plot of foreign remittance receipt across all 126 PSLM districts](figures/q5_redesign_dotplot.svg)

**What the redesign shows vs. what it gives up (≤150 words):**

This sorted dot plot replaces coarse map classes with exact survey-weighted shares for all 126 districts, exposing the full ranking and wide within-class variation hidden by Fisher–Jenks. A shaded band marks original Class 1 (0.00%–2.75%), visually revealing how it combined 43 true zeros with 28 positive districts. Color and shape separate positive shares (blue circles), exact zeros (gray circles), the seven unreliable small-sample districts with under 50 households (amber triangles), and focus district Lodhran (red star, n = 161). Every district label displays its exact sample size, and labeled vertical lines show provincial averages (KP 12.7%, Punjab* 5.6%, Balochistan 0.4%, Sindh 0.3%), clarifying within-province spread. **What it gives up:** geography. Readers can no longer see spatial clustering—such as the contiguous KP–northern Punjab remittance corridor—or regional adjacency at a glance, which the choropleth communicates immediately.
