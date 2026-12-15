# Mirrinote Data: Korean functional cosmetics

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25232150.svg)](https://doi.org/10.5281/zenodo.25232150)

Open datasets on Korean **functional cosmetics** (기능성화장품), aggregated by
[Mirrinote](https://mirrinote.com) from public records of Korea's
**Ministry of Food and Drug Safety (MFDS, 식품의약품안전처)**.

Mirrinote is a free K-beauty reference that checks Korean cosmetics against official
MFDS data: each product's functional-cosmetic report record, registered claim,
qualifying ingredients, and maker and responsible seller.

- Source: MFDS *Functional cosmetics report item information* (기능성화장품 보고품목정보), via the Korea Public Data Portal ([data.go.kr](https://www.data.go.kr), API `FtnltCosmRptPrdlstInfoService01`). Source licence: no restrictions on use (이용허락범위 제한 없음).
- Records analysed: **198,832** report records (withdrawn reports excluded)
- Data collected: **2026-12-01**
- Method: [mirrinote.com/methodology](https://mirrinote.com/methodology/)

## Files

| File | What it contains | Rows |
|---|---|---|
| [`data/functional-cosmetics-claims-by-year.csv`](data/functional-cosmetics-claims-by-year.csv) | Functional-cosmetic reports per year, and how many reports carry each registered claim | 2008–2026 |
| [`data/k-beauty-by-the-numbers.csv`](data/k-beauty-by-the-numbers.csv) | Yearly series: reports, sunscreen reports, SPF50+ PA++++ share, products with "PDRN" or "exosome" in the name | 2019–2026 |
| [`data/korean-sunscreen-2026.csv`](data/korean-sunscreen-2026.csv) | Every sun-protection report filed in 2026: date, product name, SPF, PA, water-resistance flag, reporting company | 4,144 |

Related analyses on the site:
[K-beauty by the numbers](https://mirrinote.com/k-beauty/data/k-beauty-by-the-numbers/) ·
[Korean sunscreen reports in 2026](https://mirrinote.com/k-beauty/data/korean-sunscreen-2026/)

## Column notes: `functional-cosmetics-claims-by-year.csv`

| Column | Counted when |
|---|---|
| `reports` | A report record was filed that year (by report date) |
| `brightening` | The registered claim text contains 미백 (helps brighten skin) |
| `anti_wrinkle` | The registered claim text contains 주름 (helps improve wrinkles) |
| `sun_protection` | The record has an SPF or PA value |
| `hair_dye` / `hair_bleach` | The claim text contains 염모 / 탈색 |
| `hair_loss_symptom_relief` | The claim text contains 탈모 (helps relieve hair-loss symptoms) |
| `acne_prone_skin` | The claim text contains 여드름 (helps relieve acne-prone skin) |
| `hair_removal` | The claim text contains 제모 or 체모 |

One report can carry several claims, so claim columns do not add up to `reports`.

## What this data does and does not show

- A functional-cosmetic report means the product was **reported to MFDS for a registered claim**. It does not prove that a product works for a given person, and it is not a safety or quality rating.
- Counts of a word in a **product name** (for example "PDRN" or "exosome") are not ingredient content and say nothing about efficacy.
- Claim text is mostly missing from records before 2014, so early claim counts are incomplete.
- Hair-dye, hair-loss and acne claims appear from 2017, when these categories were added to Korea's functional-cosmetic system.
- 2026 covers reports up to the collection date (2026-12-01), not the full year.
- These are counts of **report records**, not unique products or sales.

## Licence and how to cite

Mirrinote's aggregation is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit both sources:

> Mirrinote (2026). Mirrinote Data: Korean functional cosmetics (v2026.12) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25232150

See [`CITATION.cff`](CITATION.cff) for citation metadata.

## 한국어 안내

미리노트(Mirrinote)가 식품의약품안전처 「기능성화장품 보고품목정보」(공공데이터포털)를 집계해 공개하는 데이터예요.
기능성화장품 보고 기록 198,832건(취하 제외, 2026-12-01 수집)을 바탕으로, 연도별 보고 건수와 효능별 건수, 자외선 차단제 보고 목록을 CSV로 제공해요.
보고 기록은 해당 효능으로 식약처에 보고됐다는 뜻이에요. 효과나 안전성을 보장하지 않아요. 제품 이름에 성분명이 들어간 건수도 실제 함유량이나 효능을 뜻하지 않아요.
자유롭게 쓰시되 출처(미리노트, 식품의약품안전처)를 밝혀 주세요. 방법론: https://mirrinote.com/ko/methodology/

---
Maintained by Mirrinote (operated by Altoworks Inc., Seoul). Questions or corrections: open an issue.
