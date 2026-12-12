# Token Measurement Report (`kg-a` & `kg-b`)

This report measures and compares token consumption between **direct raw file reading** (full converted Excel/Markdown tables) and **Knowledge Graph querying** (`GRAPH_REPORT.md` + targeted BFS subgraphs from `graph.json`, plus exact `loc=L...` row slices when numeric cell values are required) across `kg-a` (`countries.xlsx`) and `kg-b` (`nobel.xlsx`).

---

## 1. Tokenizer & Measurement Methodology

- **Primary exact tokenizer**: `tiktoken` encoding `o200k_base` (and cross-checked with `cl100k_base`).
- **Graphify built-in heuristic** (from `graphify/benchmark.py`): `len(text) // 4` for query output and `corpus_words * 100 // 75` for corpus size.
- **Raw baseline (`Raw Full File`)**: Full converted Markdown representation produced by `graphify.detect` from each `.xlsx` workbook (`countries_22812207.md` for `kg-a`, `nobel_622da880.md` for `kg-b`) plus the query prompt.
- **Knowledge Graph modes**:
  1. **KG Subgraph + `loc` (Warm / MCP / CLI)**: Calling `graphify.serve._query_graph_text(..., mode="bfs", depth=1, token_budget=1500)` on `graph.json`. For numeric queries (`Q3`, `Q5`), the `loc=L...` line pointers returned by the graph nodes are used to read only the matching header + data rows (`+260` tokens for `Q3`, `+175` tokens for `Q5`).
  2. **Cold KG (`GRAPH_REPORT.md` + Subgraph + `loc`)**: Includes reading the full `GRAPH_REPORT.md` overview first (`2,356` tokens for `kg-a`; `4,984` tokens for `kg-b`) before running the targeted subgraph + `loc` lookup.
- **Output tokens**: Exact `o200k_base` token count of a concise, factual answer for each benchmark query (same answer payload across both approaches).

---

## 2. Corpus & Artifact Sizes

| Artifact | Dataset | Chars | Words | `o200k_base` Tokens | `cl100k_base` Tokens |
| :--- | :--- | ---: | ---: | ---: | ---: |
| `countries_22812207.md` (converted `countries.xlsx`) | `kg-a` | 56,380 | 10,971 | **18,267** | 18,402 |
| `GRAPH_REPORT.md` | `kg-a` | 8,606 | 1,041 | **2,356** | 2,365 |
| `graph.json` (314 nodes, 388 edges) | `kg-a` | 263,893 | 1,520 | **67,771** | 66,768 |
| `nobel_622da880.md` (converted `nobel.xlsx`) | `kg-b` | 169,613 | 37,294 | **52,398** | 52,627 |
| `GRAPH_REPORT.md` | `kg-b` | 16,977 | 2,196 | **4,984** | 5,065 |
| `graph.json` (1,135 nodes, 2,431 edges) | `kg-b` | 1,277,582 | 5,013 | **348,390** | 348,722 |

> Note: `graph.json` is never loaded wholesale into an LLM prompt; `graphify` traverses it locally in NetworkX and injects only the matching subgraph (`~869–1,565` tokens at `depth=1`) or `GRAPH_REPORT.md` (`2,356–4,984` tokens).

---

## 3. Benchmark Queries (`Q1`–`Q5`)

1. **Q1 (`kg-a`, relational/multi-community)**: *"Which territories are administered by the United Kingdom or France, and which UN subregions do they span?"* (40 nodes matched in BFS `depth=1`).
2. **Q2 (`kg-a`, structural/notes)**: *"How do disputed or de facto territories (Kosovo, Northern Cyprus, Transnistria, Abkhazia, South Ossetia) connect to sovereign states?"* (17 nodes matched in BFS `depth=1`).
3. **Q3 (`kg-a`, hybrid exact numeric + structural)**: *"What are the exact populations of India and China in Countries_Official and Countries_UN, and what is China's YoY change?"* (8 nodes matched in BFS `depth=1` + 6 lines via `loc=L...`).
4. **Q4 (`kg-b`, cross-community bridges)**: *"Which laureates bridge the United States and European/other communities (e.g., Ben Roy Mottelson, John O'Keefe, Christian de Duve, Marie Curie)?"* (17 nodes matched in BFS `depth=1`).
5. **Q5 (`kg-b`, hybrid exact numeric + notes)**: *"How many Nobel laureates vs prizes do the United States, United Kingdom, France, and Poland have, and why do the counts differ?"* (subgraph capped at budget `1500` + 5 lines from `By_Country_Summary` via `loc=L...`).

---

## 4. Per-Query Token Comparison (`o200k_base`)

### 4a. Direct Raw File vs. KG Subgraph + `loc` (Targeted Query Mode)

| Query | Dataset | Raw Input | Raw Output | **Raw Total** | KG Input (`sub + loc`) | KG Output | **KG Total** | Tokens Saved | **Token Reduction** |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Q1** | `kg-a` | 18,287 | 142 | **18,429** | 1,244 | 142 | **1,386** | 17,043 | **92.5%** (13.3x) |
| **Q2** | `kg-a` | 18,299 | 82 | **18,381** | 1,039 | 82 | **1,121** | 17,260 | **93.9%** (16.4x) |
| **Q3** | `kg-a` | 18,292 | 104 | **18,396** | 869 *(609+260)* | 104 | **973** | 17,423 | **94.7%** (18.9x) |
| **Q4** | `kg-b` | 52,436 | 98 | **52,534** | 1,346 | 98 | **1,444** | 51,090 | **97.3%** (36.4x) |
| **Q5** | `kg-b` | 52,426 | 83 | **52,509** | 1,565 *(1,390+175)* | 83 | **1,648** | 50,861 | **96.9%** (31.9x) |
| **Avg (`kg-a`)** | `kg-a` | 18,293 | 109 | **18,402** | 1,051 | 109 | **1,160** | **17,242** | **93.7%** (15.9x) |
| **Avg (`kg-b`)** | `kg-b` | 52,431 | 91 | **52,522** | 1,456 | 91 | **1,546** | **50,976** | **97.1%** (34.0x) |
| **Avg (All 5)** | Both | 31,948 | 102 | **32,050** | 1,213 | 102 | **1,314** | **30,735** | **95.9%** (24.4x) |

### 4b. Direct Raw File vs. Cold KG (`GRAPH_REPORT.md` + Subgraph + `loc`)

When an agent starts cold (reading `GRAPH_REPORT.md` in addition to running the targeted subgraph lookup):

| Query | Dataset | **Raw Total** | `GRAPH_REPORT.md` | KG Cold Input (`Rep + sub + loc`) | Output | **KG Cold Total** | Tokens Saved | **Token Reduction** |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Q1** | `kg-a` | 18,429 | 2,356 | 3,600 | 142 | **3,742** | 14,687 | **79.7%** |
| **Q2** | `kg-a` | 18,381 | 2,356 | 3,395 | 82 | **3,477** | 14,904 | **81.1%** |
| **Q3** | `kg-a` | 18,396 | 2,356 | 3,225 | 104 | **3,329** | 15,067 | **81.9%** |
| **Q4** | `kg-b` | 52,534 | 4,984 | 6,330 | 98 | **6,428** | 46,106 | **87.8%** |
| **Q5** | `kg-b` | 52,509 | 4,984 | 6,549 | 83 | **6,632** | 45,877 | **87.4%** |
| **Avg (`kg-a`)** | `kg-a` | 18,402 | 2,356 | 3,407 | 109 | **3,516** | **14,886** | **80.9%** |
| **Avg (`kg-b`)** | `kg-b` | 52,522 | 4,984 | 6,440 | 91 | **6,530** | **45,992** | **87.6%** |
| **Avg (All 5)** | Both | 32,050 | — | 4,620 | 102 | **4,722** | **27,328** | **85.3%** |

### 4c. Cross-Check Against `graphify benchmark` (`len // 4`, BFS `depth=3`, `budget=2000`)

Running `graphify.benchmark.run_benchmark()` directly on both graphs with actual corpus word counts:
- **`kg-a`** (`10,971` words → `14,628` heuristic corpus tokens): average query = `1,605` tokens (**9.1x** reduction / **89.0%** savings).
- **`kg-b`** (`37,294` words → `49,725` heuristic corpus tokens): average query = `1,607` tokens (**30.9x** reduction / **96.8%** savings).
