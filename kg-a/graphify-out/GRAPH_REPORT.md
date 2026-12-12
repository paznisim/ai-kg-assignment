# Graph Report - kg-a  (2026-12-12)

## Corpus Check
- Corpus is ~10,971 words - fits in a single context window. You may not need a graph.

## Summary
- 314 nodes · 388 edges · 16 communities
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 25 edges (avg confidence: 0.95)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Northern Europe & UK Territories
- Central, North & Southern Africa
- Caribbean & French/Dutch Territories
- Western Asia & Caucasus
- Oceania, Australia & New Zealand
- Eastern & Western Europe
- Workbook Schema, Continents & Sources
- Eastern Africa
- Micronesia & US Territories
- Southern & Central Asia
- Southern Europe
- Western Africa
- South America
- South-eastern Asia
- Eastern Asia
- Central America

## God Nodes (most connected - your core abstractions)
1. `UN Subregion: Caribbean` - 29 edges
2. `United Kingdom` - 26 edges
3. `UN Subregion: Eastern Africa` - 21 edges
4. `UN Subregion: Western Asia` - 19 edges
5. `UN Subregion: Western Africa` - 18 edges
6. `UN Subregion: Southern Europe` - 18 edges
7. `UN Subregion: South America` - 15 edges
8. `UN Subregion: Northern Europe` - 15 edges
9. `UN Subregion: South-eastern Asia` - 12 edges
10. `France` - 12 edges

## Surprising Connections (you probably didn't know these)
- `UN Region: Asia` --semantically_similar_to--> `Continent: Asia`  [EXTRACTED] [semantically similar]
  graphify-out/converted/countries_22812207.md → graphify-out/converted/countries_22812207.md  _Bridges community 6 → community 9_
- `UN Region: Africa` --semantically_similar_to--> `Continent: Africa`  [EXTRACTED] [semantically similar]
  graphify-out/converted/countries_22812207.md → graphify-out/converted/countries_22812207.md  _Bridges community 6 → community 1_
- `UN Region: Europe` --semantically_similar_to--> `Continent: Europe`  [EXTRACTED] [semantically similar]
  graphify-out/converted/countries_22812207.md → graphify-out/converted/countries_22812207.md  _Bridges community 6 → community 5_
- `UN Region: Oceania` --semantically_similar_to--> `Continent: Oceania`  [EXTRACTED] [semantically similar]
  graphify-out/converted/countries_22812207.md → graphify-out/converted/countries_22812207.md  _Bridges community 6 → community 4_
- `UN Subregion: Caribbean` --conceptually_related_to--> `UN Region: Americas`  [EXTRACTED]
  graphify-out/converted/countries_22812207.md → graphify-out/converted/countries_22812207.md  _Bridges community 6 → community 2_

## Hyperedges (group relationships)
- **Top 5 Most Populous Countries (India, China, US, Indonesia, Pakistan)** — graphify_out_converted_countries_22812207_country_india, graphify_out_converted_countries_22812207_country_china, graphify_out_converted_countries_22812207_country_united_states, graphify_out_converted_countries_22812207_country_indonesia, graphify_out_converted_countries_22812207_country_pakistan [EXTRACTED 1.00]
- **countries.xlsx Multi-Sheet Architecture** — graphify_out_converted_countries_22812207_sheet_countries_official, graphify_out_converted_countries_22812207_sheet_countries_un, graphify_out_converted_countries_22812207_sheet_continents_summary, graphify_out_converted_countries_22812207_sheet_sources [EXTRACTED 1.00]
- **De Facto / Disputed Territories Noted in Official Table** — graphify_out_converted_countries_22812207_country_kosovo, graphify_out_converted_countries_22812207_country_northern_cyprus, graphify_out_converted_countries_22812207_country_transnistria, graphify_out_converted_countries_22812207_country_abkhazia, graphify_out_converted_countries_22812207_country_south_ossetia, graphify_out_converted_countries_22812207_country_western_sahara_disputed [INFERRED 0.85]

## Communities (16 total, 0 thin omitted)

### Community 0 - "Northern Europe & UK Territories"
Cohesion: 0.07
Nodes (41): Anguilla (UK), Anguilla (United Kingdom), Bermuda (UK), Bermuda (United Kingdom), British Virgin Islands (UK), British Virgin Islands (United Kingdom), Canada, Cayman Islands (UK) (+33 more)

### Community 1 - "Central, North & Southern Africa"
Cohesion: 0.07
Nodes (27): Algeria, Angola, Botswana, Cameroon, Central African Republic, Chad, Congo, Democratic Republic of the Congo (+19 more)

### Community 2 - "Caribbean & French/Dutch Territories"
Cohesion: 0.09
Nodes (27): Antigua and Barbuda, Aruba (Netherlands), Bahamas, Barbados, Caribbean Netherlands (Netherlands), Cuba, Curaçao (Netherlands), Dominica (+19 more)

### Community 3 - "Western Asia & Caucasus"
Cohesion: 0.10
Nodes (22): Abkhazia, Armenia, Azerbaijan, Bahrain, Cyprus, Georgia, Iraq, Israel (+14 more)

### Community 4 - "Oceania, Australia & New Zealand"
Cohesion: 0.10
Nodes (22): Australia, Christmas Island (Australia), Cocos (Keeling) Islands (Australia), Cook Islands, Fiji, French Polynesia (France), New Caledonia (France), New Zealand (+14 more)

### Community 5 - "Eastern & Western Europe"
Cohesion: 0.10
Nodes (22): Austria, Belarus, Belgium, Bulgaria, Czech Republic, Czechia, Germany, Hungary (+14 more)

### Community 6 - "Workbook Schema, Continents & Sources"
Cohesion: 0.16
Nodes (21): Continent: Africa, Continent: Antarctica, Continent: Asia, Continent: Europe, Continent: North America, Continent: Oceania, Continent: South America, World (+13 more)

### Community 7 - "Eastern Africa"
Cohesion: 0.11
Nodes (19): Burundi, Comoros, Djibouti, Eritrea, Ethiopia, Kenya, Madagascar, Malawi (+11 more)

### Community 8 - "Micronesia & US Territories"
Cohesion: 0.15
Nodes (18): American Samoa (United States), American Samoa (US), Federated States of Micronesia, Guam (United States), Guam (US), Kiribati, Marshall Islands, Micronesia (+10 more)

### Community 9 - "Southern & Central Asia"
Cohesion: 0.12
Nodes (17): Afghanistan, Bangladesh, Bhutan, India, Iran, Kazakhstan, Kyrgyzstan, Maldives (+9 more)

### Community 10 - "Southern Europe"
Cohesion: 0.12
Nodes (17): Albania, Andorra, Bosnia and Herzegovina, Croatia, Greece, Italy, Kosovo, Malta (+9 more)

### Community 11 - "Western Africa"
Cohesion: 0.12
Nodes (17): Benin, Burkina Faso, Cape Verde, Gambia, Ghana, Guinea, Guinea-Bissau, Ivory Coast (+9 more)

### Community 12 - "South America"
Cohesion: 0.15
Nodes (13): Argentina, Bolivia, Brazil, Chile, Colombia, Ecuador, Guyana, Paraguay (+5 more)

### Community 13 - "South-eastern Asia"
Cohesion: 0.17
Nodes (12): Brunei, Cambodia, Indonesia, Laos, Malaysia, Myanmar, Philippines, Singapore (+4 more)

### Community 14 - "Eastern Asia"
Cohesion: 0.27
Nodes (10): China, Hong Kong (China), Japan, Macao (China), Macau (China), Mongolia, North Korea, South Korea (+2 more)

### Community 15 - "Central America"
Cohesion: 0.22
Nodes (9): Belize, Costa Rica, El Salvador, Guatemala, Honduras, Mexico, Nicaragua, Panama (+1 more)

## Knowledge Gaps
- **191 isolated node(s):** `Table: tblCountriesOfficial`, `Table: tblCountriesUN`, `Table: tblContinentsSummary`, `Table: tblSources`, `Indonesia` (+186 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 191 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `UN Region: Asia` connect `Southern & Central Asia` to `Western Asia & Caucasus`, `South-eastern Asia`, `Workbook Schema, Continents & Sources`, `Eastern Asia`?**
  _High betweenness centrality (0.339) - this node is a cross-community bridge._
- **What connects `Table: tblCountriesOfficial`, `Table: tblCountriesUN`, `Table: tblContinentsSummary` to the rest of the system?**
  _191 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Northern Europe & UK Territories` be split into smaller, more focused modules?**
  _Cohesion score 0.06951219512195123 - nodes in this community are weakly interconnected._
- **Why does `Continent: Asia` connect `Workbook Schema, Continents & Sources` to `Southern & Central Asia`?**
  _High betweenness centrality (0.315) - this node is a cross-community bridge._
- **Should `Central, North & Southern Africa` be split into smaller, more focused modules?**
  _Cohesion score 0.07407407407407407 - nodes in this community are weakly interconnected._
- **Should `Caribbean & French/Dutch Territories` be split into smaller, more focused modules?**
  _Cohesion score 0.09116809116809117 - nodes in this community are weakly interconnected._
- **Should `Western Asia & Caucasus` be split into smaller, more focused modules?**
  _Cohesion score 0.09523809523809523 - nodes in this community are weakly interconnected._