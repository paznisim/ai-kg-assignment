# Token Cost-Benefit & Break-Even Analysis (`kg-a` & `kg-b`)

This document evaluates the upfront construction cost of building the structured Excel workbooks and `graphifyy` knowledge graphs versus the per-query token savings measured in [measure.md](file:///C:/Users/ofern/Documents/פז/לימודים/שנה%20ב/סוכני%20AI/מטלה%2012.12/measure.md), computes exact break-even thresholds, and examines accuracy/completeness trade-offs.

---

## 1. Upfront Construction Cost (Measured from Session `transcript_full.jsonl`)

All token counts below were measured directly on the untruncated session transcript (`transcript_full.jsonl`) using `tiktoken` (`o200k_base`), alongside wall-clock timestamps for each execution phase.

> **External LLM API cost (`cost.json`)**: Both `kg-a/graphify-out/cost.json` and `kg-b/graphify-out/cost.json` record **`0` external API tokens** because semantic extraction ran inline inside the host agent session (`GEMINI_API_KEY` / `GOOGLE_API_KEY` unset) rather than calling a separate external extraction API. The real upfront cost is therefore the host agent's execution tokens shown below.

| Phase | Steps | Wall Time | User Prompt Tokens | Tool Output / Read Tokens | Planner (Thinking + Calls + Reply) | **Total Upfront Tokens** |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **1a. Build & verify `kg-a/countries.xlsx`** | 37 | 350.0s | 210 | 9,730 | 11,026 | **20,966** |
| **1b. Initial `/graphify` check (not installed)** *(discovery overhead)* | 25 | 168.0s | 104 | 9,541 | 2,074 | *11,719* |
| **1c-i. `pip install graphifyy`** *(one-time setup)* | 5 | 91.0s | 116 | 4,435 | 79 | *4,630* |
| **1c-ii. Run `graphifyy` pipeline on `kg-a`** | 37 | 205.0s | 0 | 53,377 | 10,295 | **63,672** |
| **2a. Build & verify `kg-b/nobel.xlsx`** | 40 | 190.0s | 236 | 9,970 | 13,573 | **23,779** |
| **2b. Run `graphifyy` pipeline on `kg-b`** | 30 | 115.0s | 0 | 69,859 | 9,202 | **79,061** |

### Upfront Totals by Scope

- **KG-only upfront build cost** (building the knowledge graph on top of an existing workbook):
  - `kg-a`: **63,672 tokens** (`205.0s`)
  - `kg-b`: **79,061 tokens** (`115.0s`) — reading the `52,398`-token converted Markdown dominated tool tokens (`69,859`).
  - Combined (`kg-a + kg-b`): **142,733 tokens** (`320.0s`)
- **End-to-end upfront cost (Excel scraping/formatting + KG build)**:
  - `kg-a`: `20,966 + 63,672` = **84,638 tokens** (`555.0s`)
  - `kg-b`: `23,779 + 79,061` = **102,840 tokens** (`305.0s`)
  - Combined (`kg-a + kg-b`): **187,478 tokens** (`860.0s`)
  - *(Note: including one-time `/graphify` discovery + `pip install graphifyy` adds `16,349` tokens to the first session only.)*

---

## 2. Break-Even Calculation ($N$ Queries to Pay Back Upfront Cost)

Let:
- $C_{\text{upfront}}$ = upfront construction tokens
- $\Delta T_{\text{query}} = \overline{T}_{\text{raw}} - \overline{T}_{\text{KG}}$ = average tokens saved per query (from `measure.md`)
- Break-even point: $N^* = \dfrac{C_{\text{upfront}}}{\Delta T_{\text{query}}}$, and integer break-even query count $\lceil N^* \rceil$.

| Scope | Avg Savings / Query (Subgraph + `loc`) | Avg Savings / Query (Cold: `GRAPH_REPORT` + Subgraph + `loc`) | Upfront (KG-Only) | **Break-Even $N$ (KG-Only)** | Upfront (Excel + KG) | **Break-Even $N$ (Excel + KG)** |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **`kg-a`** (`countries.xlsx`, ~11k words) | 17,242.0 | 14,886.0 | 63,672 | **3.69 → 4 queries** *(warm)*<br>**4.28 → 5 queries** *(cold)* | 84,638 | **4.91 → 5 queries** *(warm)*<br>**5.69 → 6 queries** *(cold)* |
| **`kg-b`** (`nobel.xlsx`, ~37k words) | 50,975.5 | 45,991.5 | 79,061 | **1.55 → 2 queries** *(warm)*<br>**1.72 → 2 queries** *(cold)* | 102,840 | **2.02 → 3 queries** *(warm)*<br>**2.24 → 3 queries** *(cold)* |
| **Combined (`kg-a` + `kg-b`)** | 30,735.4 | 27,328.2 | 142,733 | **4.64 → 5 queries** *(warm)*<br>**5.22 → 6 queries** *(cold)* | 187,478 | **6.10 → 7 queries** *(warm)*<br>**6.86 → 7 queries** *(cold)* |

### Key Takeaways on Break-Even
1. **Corpus size drives payoff speed**: Even though `kg-b` had a slightly higher KG build cost (`79,061` vs `63,672`), its raw corpus is `2.87x` larger (`52,398` vs `18,267` tokens), so **each `kg-b` query saves ~46k–51k tokens** and pays back the entire KG build in **just 2 queries** (or **3 queries** even if including the Wikipedia-to-Excel scraping build!).
2. **`kg-a` pays back in 4–6 queries**: Because `countries.xlsx` (`18,267` tokens) fits inside a single prompt, `graphify`'s corpus check flagged `needs_graph: false`. Still, once more than **4–5 queries** are run against `kg-a`, the graph becomes net token-positive.
3. **At 20 queries on `kg-b`**:
   - Raw approach: $20 \times 52,522 \approx 1,050,440$ tokens.
   - KG approach (including `79,061` build + $20 \times 1,546$ query): `109,981` tokens — an **89.5% net lifecycle reduction** (`~940k` tokens saved).

---

## 3. Accuracy & Completeness Trade-Offs

Empirical inspection of `graph.json`, `GRAPH_REPORT.md`, and `Q1`–`Q5` reveals a clear split between **structural/relational fidelity** and **tabular numeric precision**:

### Where the Knowledge Graph Excels (Zero/Minimal Loss)
- **Topology, hierarchy, and cross-cutting links (`Q1`, `Q2`, `Q4`)**: `graph.json` preserves every sheet-to-table-to-source citation (`Sources`), every country-to-subregion-to-region containment link (`kg-a`), every dependency-to-sovereign-state link (`(UK)`, `(France)`, `(US)`), and every laureate-to-country-to-category relationship (`kg-b`).
- **Discovery of non-obvious bridges**: Louvain clustering and betweenness centrality automatically surface cross-community bridges that flat spreadsheets obscure—e.g., `UN Region: Asia` bridging 4 Asian subregions (`betweenness = 0.339`), or laureates like `Ben Roy Mottelson`, `John O'Keefe`, `Christian de Duve`, and `Marie Curie` bridging multiple national communities.
- **Provenance & auditability**: Every node and edge carries `confidence` (`EXTRACTED` `94%`, `INFERRED` `6%`, `AMBIGUOUS` `0%`) and exact `source_file` + `source_location` (`L...`) line references.

### Where Summarization / Graph-Only Querying Loses Precision
1. **Cell-level numeric attributes are omitted**: `graphify` models entities and relations, not numeric spreadsheet cells. Neither `GRAPH_REPORT.md` nor `graph.json` stores `Population` (`1,429,404,000`), `Share_of_World` (`17.2%`), `YoY_Change_Pct` (`-0.18%`), `Laureate_Count_Min/Max` (`426`, `1–6`), or `Year` (`1903`, `2026`). Answering `Q3` or `Q5` from the graph alone would fail or hallucinate unless raw rows are consulted.
2. **Budget truncation on high-degree hubs**: On hub nodes like `United States` (428 edges in `kg-b`), `BFS depth=2` matches `498–1,049` nodes and truncates at the `~2,000`-token default budget (`Q5` hits `722` nodes even at `depth=1`), dropping tail neighbors unless narrowed via `depth=1`, `path`, `explain`, or raised `--budget`.
3. **Global aggregations & sorting**: Questions like *"Sum the population of all African countries excluding World"* or *"Average laureates per year 1990–2020"* cannot be answered reliably from a `1,500`-token BFS subgraph because partial node samples undercount totals.
4. **Name-variant duplication**: Slight naming differences across Wikipedia tables (`Marie Curie` vs `Marie Skłodowska-Curie`, `Mario J. Molina` vs `Mario José Molina Henríquez`, `Czech Republic` vs `Czechia`) can create separate nodes unless canonicalized or linked via `semantically_similar_to`.

### Recommended Hybrid Architecture (Combining KG + Structured Tables)

To get **~85%–97% token savings** with **100% numeric accuracy**:
1. **Use `GRAPH_REPORT.md` + `graphify` (`query` / `path` / `explain`) as the router**: Identify relevant entities, communities, cross-table relationships, and exact `loc=L...` line pointers.
2. **Use targeted row reads (`loc=L...`) or Excel/pandas/SQL queries for numbers and aggregations**: Read only the 2–6 cited lines (`~175–260` tokens in `Q3` and `Q5`) or execute deterministic Python/openpyxl aggregations directly against `countries.xlsx` / `nobel.xlsx` rather than loading the entire 18k–52k-token table into the LLM context.
3. **Match depth to hub degree**: Default to `depth=1` or `graphify path` on high-degree hubs (`United States`, `United Kingdom`, `UN Subregion: Caribbean`) to avoid hitting the `2,000`-token truncation wall.
