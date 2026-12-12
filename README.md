# Wikipedia Knowledge Graph Assignment (`kg-a` & `kg-b`)

This repository/project constructs structured Excel workbooks (`ListObject` tables with full Wikipedia source provenance) for two encyclopedic datasets—**World Countries & Population (`kg-a`)** and **Nobel Prize Laureates & Countries (`kg-b`)**—transforms both into queryable knowledge graphs using `graphifyy` (`0.9.129`), and evaluates token efficiency, break-even thresholds, and accuracy trade-offs.

---

## 1. Project Overview & Folder Structure

```text
מטלה 12.12/
├── README.md                              # Project documentation and assignment summary
├── measure.md                             # Exact tiktoken (o200k_base) raw vs. KG query measurements
├── tokens.md                              # Upfront build cost, break-even N, and accuracy analysis
├── צילומי מסך/                            # Screenshots folder
│   ├── kg-a-graph.png.png                 # kg-a graph.html visualization screenshot
│   └── kg-b-graph.png.png                 # kg-b graph.html visualization screenshot
├── kg-a/                                  # Dataset A: Wikipedia Countries & Population
│   ├── countries.xlsx                     # 4 sheets, all formatted as named Excel Tables
│   └── graphify-out/
│       ├── graph.json                     # Knowledge graph (314 nodes, 388 edges, 16 communities)
│       ├── GRAPH_REPORT.md                # Graph audit report (god nodes, bridges, questions)
│       ├── graph.html                     # Interactive D3 browser visualization
│       ├── converted/countries_22812207.md
│       ├── cost.json
│       └── manifest.json
└── kg-b/                                  # Dataset B: Wikipedia Nobel Laureates
    ├── nobel.xlsx                         # 5 sheets, all formatted as named Excel Tables
    └── graphify-out/
        ├── graph.json                     # Knowledge graph (1,135 nodes, 2,431 edges, 54 communities)
        ├── GRAPH_REPORT.md                # Graph audit report (god nodes, bridges, questions)
        ├── graph.html                     # Interactive D3 browser visualization
        ├── converted/nobel_622da880.md
        ├── cost.json
        └── manifest.json
```

---

## 2. Datasets, Sources, Caveats & Graph Statistics

### `kg-a`: Countries & Population (`countries.xlsx`)

**Named Excel Tables (`ListObject`):**
- `Countries_Official` (`tblCountriesOfficial`, `A1:H241`, **240** rows) — latest official national censuses, estimates, and projections (`1` `World` row + `239` country/territory rows), with resolved footnote text in `Notes`.
- `Countries_UN` (`tblCountriesUN`, `A1:H239`, **238** rows) — UN mid-year (`1 July`) 2022 & 2023 population estimates, YoY % change, UN continental region, and UN statistical subregion (`1` `World` row + `237` entities).
- `Continents_Summary` (`tblContinentsSummary`, `A1:I9`, **8** rows) — 2021 continental population distribution, 2010–2013 annual growth rates, and 2025 entity counts (`1` `World` row + `7` continents).
- `Sources` (`tblSources`, `A1:H4`, **3** rows) — Wikipedia URLs, titles, section/table references, and UTC retrieval date (`2026-12-12 15:40 UTC`).

**Wikipedia Sources (`kg-a`):**
1. `https://en.wikipedia.org/wiki/List_of_countries_and_dependencies_by_population` (*Section: List, Wikitable 1*)
2. `https://en.wikipedia.org/wiki/List_of_countries_and_dependencies_by_population_(United_Nations)` (*Section: List, Wikitable 1*)
3. `https://en.wikipedia.org/wiki/List_of_continents_and_continental_subregions_by_population` (*Section: Distribution of populations by continent, Wikitable 2*)

**Key Data Caveats (`kg-a`):**
- Each data table includes a `World` aggregate row (`Entity_Type = "World"`); filter `Entity_Type <> "World"` before summing.
- `World` differs slightly from the sum of entity rows (`Countries_Official`: `8,232,000,000` vs. `8,075,916,207` due to mixed reference dates `2020–2026`; `Countries_UN`: `8,091,734,930` vs. `8,090,964,927`; `Continents_Summary`: `7,909,295,151` vs. `7,907,955,693`).
- `Share_of_World` values `<0.05%` are reported as `0%` (`0.0%`) in Wikipedia; `Continents_Summary` combines 2021 populations, 2010–2013 growth rates, and 2025 state counts (`Antarctica = 0`).

**Knowledge Graph Stats (`kg-a/graphify-out/`):**
- **314 nodes · 388 edges** *(collapsed from 393 raw edges)* · **3 hyperedges** · **16 labeled communities**
- **Extraction audit**: `94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS` (`0` external API tokens in `cost.json`)
- **Top God Nodes**: `UN Subregion: Caribbean` (29 edges), `United Kingdom` (26), `UN Subregion: Eastern Africa` (21), `UN Subregion: Western Asia` (19), `UN Subregion: Western Africa` (18).

---

### `kg-b`: Nobel Prize Laureates (`nobel.xlsx`)

**Named Excel Tables (`ListObject`):**
- `By_Country_Summary` (`tblByCountrySummary`, `A1:H84`, **83** rows) — ranked countries with `Laureate_Count_Min/Max`, `Prize_Count_Min/Max`, `Is_Range`, and resolved `[Note 1]`–`[Note 4]` footnotes.
- `Country_Laureates` (`tblCountryLaureates`, `A1:F1264`, **1,263** rows) — per-country laureate listings across 81 country sections with `Category`, integer `Year`, `Birth_Place_Only_Asterisk`, and `Details_and_Notes`.
- `Prizes_By_Year` (`tblPrizesByYear`, `A1:I127`, **126** rows) — annual matrix (`1901`–`2026`) across all 6 categories with `Awarded_Categories_Count` and `Total_Laureates_Count`.
- `Laureate_Awards` (`tblLaureateAwards`, `A1:D1037`, **1,036** rows) — normalized long-form award table (`Year`, `Category`, `Laureate`, `Co_Recipients_In_Category`).
- `Sources` (`tblSources`, `A1:H5`, **4** rows) — Wikipedia URLs, titles, section/table references, and UTC retrieval date (`2026-12-12 15:55 UTC`).

**Wikipedia Sources (`kg-b`):**
1. `https://en.wikipedia.org/wiki/List_of_Nobel_laureates_by_country` (*Summary Wikitable 1* & *81 country ordered lists*)
2. `https://en.wikipedia.org/wiki/List_of_Nobel_laureates` (*List of laureates Wikitable 1, 1901–2026*)

**Key Data Caveats (`kg-b`):**
- Laureates affiliated with multiple countries appear under each country section (`1,263` country-laureate attributions vs. `1,036` award rows); `Birth_Place_Only_Asterisk = TRUE` marks birth-place-only listings per Wikipedia's `*` convention.
- `Taiwan` is listed as a range (`1–6`), stored numerically in `Min/Max` columns (`Is_Range = TRUE`). `United States` (`426` vs. `429`), `United Kingdom` (`143` vs. `144`), `France` (`78` vs. `79`), and `Poland` (`19` vs. `20`) have higher prize counts than laureate counts due to two-time laureates.
- `Economic Sciences` began in `1969` (`—` for `1901–1968`), and `1940–1942` WWII cancellations (`Cancelled due to World War II`) were expanded across spanned cells and excluded from `Laureate_Awards`.

**Knowledge Graph Stats (`kg-b/graphify-out/`):**
- **1,135 nodes · 2,431 edges** *(collapsed from 2,569 raw edges)* · **3 hyperedges** · **54 labeled communities** *(49 shown in report, 5 thin `<3`-node communities omitted)*
- **Extraction audit**: `94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS` (`0` external API tokens in `cost.json`)
- **Top God Nodes**: `United States` (428 edges), `Nobel Category: Physiology or Medicine` (242), `Nobel Category: Physics` (241), `Nobel Category: Chemistry` (208), `United Kingdom` (146).

---

## 3. Token Savings & Break-Even Summary

Detailed methodology, per-query breakdowns (`Q1`–`Q5`), and exact `tiktoken` (`o200k_base`) counts are documented in [measure.md](measure.md) and [tokens.md](tokens.md).

| Dataset | Raw Corpus (`o200k_base`) | Avg Raw Query Total | Avg KG Query (`sub + loc`) | Avg Cold KG (`Report + sub + loc`) | Token Reduction | Upfront KG Build Cost | Break-Even $N$ (KG-Only) | Break-Even $N$ (Excel + KG) |
| :--- | ---: | ---: | ---: | ---: | :--- | ---: | :--- | :--- |
| **`kg-a`** (`Q1`–`Q3`) | 18,267 | 18,402 | 1,160 *(15.9x)* | 3,516 *(5.2x)* | **93.7%** *(warm)* / **80.9%** *(cold)* | 63,672 *(205.0s)* | **4** *(warm)* / **5** *(cold)* | **5** *(warm)* / **6** *(cold)* |
| **`kg-b`** (`Q4`–`Q5`) | 52,398 | 52,522 | 1,546 *(34.0x)* | 6,530 *(8.0x)* | **97.1%** *(warm)* / **87.6%** *(cold)* | 79,061 *(115.0s)* | **2** *(warm)* / **2** *(cold)* | **3** *(warm)* / **3** *(cold)* |
| **Combined** (`Q1`–`Q5`) | 70,665 | 32,050 | 1,314 *(24.4x)* | 4,722 *(6.8x)* | **95.9%** *(warm)* / **85.3%** *(cold)* | 142,733 *(320.0s)* | **5** *(warm)* / **6** *(cold)* | **7** *(warm)* / **7** *(cold)* |

**Accuracy & Hybrid Pattern Takeaway:**
- Pure graph queries (`graph.json` + `GRAPH_REPORT.md`) answer structural, community, and cross-entity bridge questions (`Q1`, `Q2`, `Q4`) with **92.5%–97.3%** token savings.
- Because `graphify` does not store numeric spreadsheet cell values, numeric/aggregation queries (`Q3`, `Q5`) pair graph routing (`loc=L...` line pointers) with targeted row reads (`+175–260` tokens) or Python/Excel queries—achieving **100% numeric accuracy** while preserving **81.9%–96.9%** token reduction.

---

## 4. Screenshots & Validation Evidence

### Captured Visualizations (`צילומי מסך/`)
- **`kg-a` Interactive Graph (`kg-a/graphify-out/graph.html`)**: ![kg-a graph visualization](צילומי%20מסך/kg-a-graph.png.png)
- **`kg-b` Interactive Graph (`kg-b/graphify-out/graph.html`)**: ![kg-b graph visualization](צילומי%20מסך/kg-b-graph.png.png)

### Additional Evidence Placeholders
- **Chrome Session (Live Browser View of `graph.html` / Wikipedia Sources)**:
  - `[Placeholder: Insert Chrome browser screenshot showing kg-a/graphify-out/graph.html and/or kg-b/graphify-out/graph.html with community inspector open]`
- **Lecturer Checkpoint Validations**:
  - `[Placeholder: Checkpoint 1 — Excel ListObject tables & Sources sheet validation screenshot]`
  - `[Placeholder: Checkpoint 2 — graphifyy execution & graphify-out artifact verification screenshot]`
  - `[Placeholder: Checkpoint 3 — measure.md & tokens.md review / checkpoint approval screenshot]`

---

## 5. Submission Notes

- **GitHub Repository**: Ensure `kg-a/`, `kg-b/`, `measure.md`, `tokens.md`, `README.md`, and `צילומי מסך/` (including all screenshots) are committed and pushed to the assignment GitHub repository, and verify relative links render cleanly on GitHub.
- **Word Template → PDF Report**: Populate the course Word template with the project overview, screenshots, `measure.md` comparison tables, `tokens.md` break-even & trade-off conclusions, and repository link, then export to **PDF** without broken images or truncated tables.
- **Individual Moodle Submission**: Each student must submit their own PDF report (and GitHub repository link if required by the Moodle assignment form) individually on Moodle before the deadline.
