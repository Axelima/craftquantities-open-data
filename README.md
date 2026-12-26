# Craft Quantities open data and CraftQuantities-Bench

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25661633.svg)](https://doi.org/10.5281/zenodo.25661633) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/) [![Hugging Face](https://img.shields.io/badge/Hugging%20Face-dataset-yellow.svg)](https://huggingface.co/datasets/Craftquantities/craftquantities-open-data) [![Kaggle](https://img.shields.io/badge/Kaggle-dataset-20BEFF.svg)](https://www.kaggle.com/datasets/ionalexandrutanasie/craft-quantities-construction-data-and-bench)

**The open data behind an estimating platform.** Version 1.12.0, 2026-12-26. Craft Quantities ([craftquantities.com](https://craftquantities.com/)) is free construction estimating software that runs in the browser: it turns a plan or a job into a bill of materials and a proposal. Underneath it is one calculation engine (version 1.12.0) whose every method is published with its sources and its test cases. This dataset is that engine's open data: the calculator definitions and their inputs, 4,192 test vectors, the method library, exact unit factors, cited reference tables, a cross-market glossary, the register of codes and standards the methods follow, and the public ledger of corrections. It is the data the live site served on 2026-12-26 (commit `290cea4457`).

It also carries two benchmarks built from the same test vectors: **CraftQuantities-Bench** (4,192 items, one per vector) and a byte-for-byte copy of the site's prompt-ready **Construction Quantities Benchmark (CQB)**, current edition `5fb0ddc35af5` (3,977 items), with its earlier editions.

Everything here is published by the site under **CC BY 4.0**. Values are copied verbatim from the files and only reshaped into tables.

- DOI of this version: [10.5281/zenodo.25661633](https://doi.org/10.5281/zenodo.25661633) · all versions (concept DOI): [10.5281/zenodo.24679326](https://doi.org/10.5281/zenodo.24679326)
- Hugging Face: https://huggingface.co/datasets/Craftquantities/craftquantities-open-data
- Kaggle: https://www.kaggle.com/datasets/ionalexandrutanasie/craft-quantities-construction-data-and-bench
- The open-data page of the site: https://craftquantities.com/developers/open-data/
- The API and its documentation: https://craftquantities.com/api/ · the engine over REST and MCP: https://api.craftquantities.com/ (MCP setup: https://craftquantities.com/developers/mcp/)

## What is in it

| Config | Rows | One row is | Taken from | Read before use |
|---|---:|---|---|---|
| `bench` | 4,192 | a benchmark item built from one test vector: a question in plain text with every input, the expected value, its unit and its absolute tolerance | `test_vectors`, one item per vector | Scores agreement with the site's calculators, not the truth of a construction figure. |
| `calculators` | 1,134 | one calculator of the engine: title, category, description, page, version, last verified date, its cited sources | `/api/v1/calculators/<slug>.json` | A calculator states its own method and assumptions on its page; the row is a summary of that, not a design. |
| `calculator_inputs` | 5,603 | one input of one calculator: type, dimension, base unit, default, bounds, select options, whether it is money | the same calculator files | Defaults are the values a page opens on, not recommended values for a job. |
| `test_vectors` | 4,192 | one published test case: inputs in base units, expected value, unit, tolerance, basis, worked steps | the same calculator files | Written by the people who wrote the calculators: first-party checks, not independent review. |
| `formulas` | 28 | one equation of the method library, with symbols, MathML, the calculators bound to it and the vectors pinned to it | `/formulas/<family>.json` (shown to people at /methods/) | An equation is only as good as the inputs and the scope its page states. |
| `units` | 163 | one unit with its exact factor (and offset, for temperature) to the base unit of its dimension | `/api/v1/units.json` | Factors are exact definitions; trade sizes (nominal lumber, bag sizes) are not units and are not here. |
| `reference_tables` | 50 | one reference table: title, summary, what it leaves out, its columns | `/api/v1/reference/<table>.json` | Read the `excludes` field before using a table. |
| `reference_rows` | 1,773 | one row of a reference table: its cells as JSON, **its own source**, the calculators that use it | the same reference files | Many values are typical bands from published sources, not product data: a maker's sheet for the product bought governs. |
| `reference_cells` | 16,920 | the same rows, one cell per line: a value, or a low / typical / high band, or text, with the unit and the row's source | the same reference files | As `reference_rows`. |
| `glossary` | 153 | one construction concept with its names in US, Canadian, UK and Australian usage and how close each name is | `/api/v1/glossary.json` | Trade words overlap without being equal; the `confusions` field names the traps. |
| `standards_codes` | 22 | one code family (for example the IRC, the NEC, the Eurocodes): publisher, scope, region, editions | `/api/v1/standards.json` | A register of which documents exist and where they apply. It holds no text of any standard. |
| `standards_bodies` | 18 | one publisher of standards | `/api/v1/standards.json` | As above. |
| `standards_citations` | 89 | one calculator citing one section of one standard | `/api/v1/standards/<body>/<id>.json` | A citation says which section a method follows; the adopted local edition decides on a real job. |
| `corrections` | 141 | one confirmed error the site published: what was wrong, what is right, what now prevents it | `/api/v1/corrections.json` | The ledger of the site's own mistakes, kept public on purpose. |
| `retired_aliases` | 111 | one calculator address retired since 1.9.0, mapped to the calculator that answers it now, with the live redirect and the engine's resolution | `/api/v1/ids.json` and the live site | Probed on the release day; the live site can change later. |
| `vector_changes` | 788 | one test vector of 1.10.4 and what became of it in 1.12.0: unchanged ids are not listed; moved, changed value, rewritten, dropped, withdrawn or added | this dataset and version 1.10.4 | Built by matching inputs and units; read with `checks/compare-1.10.4.json`. |

Each table is in `data/<table>.parquet` and `jsonl/<table>.jsonl` with the same rows. `manifest.json` lists every file with its row count and SHA-256, the API counts each table was checked against, and what was left out. Fields that hold nested values (inputs, options, cells, sources) are JSON strings, so every table loads as a flat frame.

`cqb/` holds the CQB as the site publishes it: `cqb/cqb-v1.jsonl` (edition `5fb0ddc35af5`, 3,977 items, SHA-256 `5fb0ddc35af5aa425b845260e84d4ad9f952accb5f188a43950fb8edc3f2fa2c`) and its manifest `cqb/benchmark.json`; `cqb/editions/` keeps the earlier published editions unchanged: `b63c6e3dd735` (3,520 items), `b760c44728bc` (3,519 items), `fe6900c8ced8` (3,521 items), `fb7b9e8613f1` (3,589 items). An edition is the first twelve hex digits of its file's SHA-256, so anyone can confirm which edition a copy is.

## Load it in three lines

```python
from datasets import load_dataset
bench = load_dataset("Craftquantities/craftquantities-open-data", "bench", split="test")
print(bench[0]["question"], bench[0]["expected_value"], bench[0]["expected_unit"])
```

```python
import pandas as pd
calcs = pd.read_parquet("hf://datasets/Craftquantities/craftquantities-open-data/data/calculators.parquet")
print(calcs[["slug", "title", "calculator_version"]].head())
```

```sql
-- DuckDB
SELECT category, count(*) AS items
FROM 'hf://datasets/Craftquantities/craftquantities-open-data/data/bench.parquet'
GROUP BY category ORDER BY items DESC;
```

The pandas line needs `huggingface_hub` installed (it provides `hf://`). From the Zenodo or Kaggle zip, read the same files from the unpacked folder: `pd.read_parquet("data/calculators.parquet")`, or in DuckDB `FROM 'data/bench.parquet'`. To pin this version on Hugging Face, pass `revision="1.12.0"`.

## CraftQuantities-Bench and the CQB

Both ask a model for the number a published calculator gives for stated inputs.

- **CraftQuantities-Bench** (`bench`): one item per test vector. The question names the calculator, lists every input in its base unit and ends with the unit wanted. An answer is right when `abs(answer - expected_value) <= abs_tolerance`, in `expected_unit`. Nothing else is needed to score it.
- **CQB** (`cqb/`): the site's own prompt-ready edition. Each item has a metric and a US customary prompt, the answer in both, and a tolerance in decimal places. Vectors that cannot make a fair question are left out and counted by reason in `cqb/benchmark.json`: takes or returns money 123, needs an input the vector leaves undefined 25, refused by the calculator 8, restates an input 10, a negative clamped to zero 11, nothing to measure 17, an input out of range 21. The method, the fields and the marking rule are at [https://craftquantities.com/benchmark/](https://craftquantities.com/benchmark/) and [https://craftquantities.com/benchmark/#scoring](https://craftquantities.com/benchmark/#scoring).

**What they measure, and what not.** They measure whether a model, alone or with tools, reproduces these calculators' answers on these inputs. The expected values come from test vectors written by the people who wrote the calculators: the set is first-party. Agreement with it is not proof that a figure is right for a real building, which depends on the drawings, the product bought, the local code edition and the people responsible for the work.

### Leaderboard as it stands

The site publishes one closed-book run at [https://craftquantities.com/benchmark/leaderboard/](https://craftquantities.com/benchmark/leaderboard/), with every reply. As it stands on 2026-12-26: run on 2026-12-04, on edition `fb7b9e8613f1` (an earlier edition, kept in `cqb/editions/`), a seeded sample of 94 items asked once in metric and once in US customary units (188 questions per model), temperature 0, a fixed answer format, marked right only when the number is within the item's tolerance in the unit asked. 10 models were marked; 1 more could not be marked because it returned no answer within the output budget. The run has **not** been repeated on the current edition `5fb0ddc35af5`; with 94 items the intervals overlap, so the order of the models near the top is not settled.

| Model | Maker | Right | Of | Accuracy | 95% interval |
|---|---|---:|---:|---:|---|
| Gemini 4 Hydrogen | Google | 187 | 188 | 99.5% | 97.0 to 99.9% |
| Gemini 3.8 Flash | Google | 186 | 188 | 98.9% | 96.2 to 99.7% |
| Claude Sonnet 5.5 | Anthropic | 185 | 188 | 98.4% | 95.4 to 99.5% |
| Grok 4.7 | xAI | 185 | 188 | 98.4% | 95.4 to 99.5% |
| Claude Opus 5.5 | Anthropic | 184 | 188 | 97.9% | 94.7 to 99.2% |
| GPT-5.6 | OpenAI | 184 | 188 | 97.9% | 94.7 to 99.2% |
| Gemini 4 Carbon | Google | 183 | 188 | 97.3% | 93.9 to 98.9% |
| DeepSeek V4 Pro | DeepSeek | 182 | 188 | 96.8% | 93.2 to 98.5% |
| Qwen4 Max | Alibaba (Qwen) | 182 | 188 | 96.8% | 93.2 to 98.5% |
| Llama 4 Maverick | Meta | 173 | 188 | 92.0% | 87.3 to 95.1% |

## Sources and limits

- **Not ground truth.** Test vectors and benchmark answers are the site's own calculators' outputs. Reference rows keep their own source on every row (`source_kind`, `source_text`); many are typical ranges, not product data. Glossary equivalences are approximate by nature.
- **Quantities only.** No prices: where an input is money (`is_money`), the reader supplies it. Nothing here is structural, electrical, gas or fire design, or a code check for a particular job.
- **Left out:** the reference table `production-rates` (68 rows). Labour production rates: rule-of-thumb person-hour bands, most rows cite no checked source. Not ground truth, so not in this dataset.
- **Third-party attribution:** 108 steel-section rows derived from the AISC Shapes Database v16.0 are marked `derived_from_aisc = true`; keep that attribution when you reuse them.
- **A snapshot.** The live API keeps changing; this version is fixed by its SHA-256 sums. Corrections found later are logged at [https://craftquantities.com/corrections/](https://craftquantities.com/corrections/).

## What changed since 1.10.4

| Table | 1.10.4 | 1.12.0 | Change | Why |
|---|---:|---:|---:|---|
| `bench` | 3,748 | 4,192 | +444 | one item per test vector, as test_vectors |
| `calculator_inputs` | 5,019 | 5,603 | +584 | -0 inputs of the pages retired in 1.12.0, +627 inputs new on kept pages, -43 inputs dropped on kept pages |
| `calculators` | 1,145 | 1,134 | -11 | -11 calculators withdrawn from the platform with no successor page (blast-glazing-rating-checker, home-equity-loan-calculator, home-improvement-loan-payment-calculator, loan-to-value-and-deposit-calculator, mortgage-affordability-calculator, ontario-land-transfer-tax-calculator, property-tax-increase-calculator, refinance-break-even-calculator, rent-vs-buy-calculator, uk-commercial-stamp-duty-calculator, uk-stamp-duty-calculator); 0 slugs retired in 1.12.0 and folded into kept pages (retired_aliases); 0 calculators added |
| `corrections` | 43 | 141 | +98 | +98 ledger entries: masonry-limits-on-the-unsafe-side, gas-table-row-stopped-at-200-ft, gas-pipe-capacity-ignored-the-length, form-brace-missed-the-load-at-the-top, formwork-pressure-one-step-low-for-slag-and-fly-ash, glass-guard-point-load-not-checked, propane-tables-are-not-in-cubic-feet, deck-ledger-fewer-screws-than-the-code-table, stage-payments-guide-cancellation-right, low-roof-wind-zones-drawn-too-narrow, one-way-slab-asked-for-the-clear-span, shaft-wall-height-counted-deflection-only, trench-pages-opened-on-type-b-soil, safety-warnings-missing-beside-the-answer, heating-and-cooling-by-floor-area-read-too-large, form-ties-with-too-little-safety, fire-glass-clearances-no-document-gives, block-control-joints-at-twice-the-height, three-pages-read-under-their-own-documents, frost-insulation-opened-on-the-dry-r-value, electrical-pages-gave-their-largest-size, stepped-foundation-least-depth-at-the-wrong-end, alternating-tread-angle-not-read, sandbags-counted-as-a-single-stack, formwork-guide-braces-and-ties-the-wrong-way, loft-guides-left-out-the-ceiling-ties-and-asbestos, eleven-pages-did-not-name-a-danger, invoices-billed-a-change-twice-and-taxed-the-labor, project-sheet-wrote-a-figure-over-another-line, fast-typing-in-the-project-sheet-lost-its-first-key, shared-project-links-carried-the-notes, drywall-screws-were-the-same-for-every-sheet, sentences-beside-the-corrected-figures-could-mislead, tile-page-let-movement-joints-stand-too-far-apart, words-of-danger-were-answered-with-calculators, invoice-with-a-minus-line-went-to-accounting-without-it, roof-takeoff-asked-for-a-footprint-and-meant-the-roof, pergola-slats-do-not-steady-the-posts, fractions-lost-or-run-together-in-pdf-files, warnings-that-stood-in-closed-lists, slab-and-footing-bars-with-no-offcuts, metric-rebar-grid-one-bar-short, ceiling-screws-one-to-a-square-foot, deck-footings-ignored-the-house, carpet-laid-only-along-the-length, cast-and-steel-stairs-that-turn-counted-as-one-flight, pergola-rafters-stopped-at-the-posts, deck-joist-row-named-a-rim-it-did-not-count, fence-gates-changed-only-the-hardware, separate-runs-rounded-as-one, ice-barrier-was-the-bare-strip, rolls-and-boards-by-bare-area, trims-pooled-and-butted, brick-mortar-had-no-waste, sub-base-weighed-loose, roof-pitch-and-slope-factor-parted, gables-and-raking-walls-left-out, pool-base-measured-under-the-pool, ceiling-panels-by-area, irrigation-one-valve-for-every-lawn, rainscreen-fixings-for-28-battens-of-41, casing-sticks-joined-from-offcuts, concrete-driveway-had-no-waste, wall-mortar-and-render-read-short, takeoff-rows-that-were-missing, attic-bags-ignored-the-target, carpet-did-not-follow-the-floor, small-disagreements-inside-one-bill, tile-adhesive-for-one-notch, pool-chlorine-range-credited-to-the-code, guide-pack-counts-misstated, bond-beam-grout-at-a-core-section, stucco-bag-coverage-had-no-source, takeoffs-left-a-material-out, spread-rates-no-sheet-supports, defaults-against-the-maker-s-sheet, bags-and-nails-short-of-the-maker-s-rate, benchmark-ids-named-positions, weather-barrier-hung-from-the-top, water-meter-and-floor-backer-board-read-low, aggregate-batch-weights-one-percent-heavy, snow-drift-left-out-the-importance-factor, blown-insulation-bag-opened-too-large, ridge-cap-started-at-the-wrong-end, air-conditioner-size-by-floor-area, furnace-and-stove-size-by-floor-area, pavement-traffic-growth, well-tank-a-third-usable-at-any-switch, car-charger-counted-at-125-percent-in-the-service, bolt-lines-longer-than-38-inches, block-shear-of-the-strips-outside-the-bolts, wall-form-ties-without-a-wale, wallpaper-double-rolls-by-area-alone, openings-taken-off-a-measured-area, deck-steps-stood-on-a-house-flight, fence-ballast-counted-tipping-and-not-sliding, room-tape-left-out-the-upright-corners, numbers-to-call-were-american-for-everybody |
| `formulas` | 28 | 28 | +0 | no change |
| `glossary` | 153 | 153 | +0 | no change |
| `reference_cells` | 16,920 | 16,920 | +0 | no change |
| `reference_rows` | 1,773 | 1,773 | +0 | no change |
| `reference_tables` | 50 | 50 | +0 | no change |
| `retired_aliases` | 112 | 111 | -1 | +0 slugs retired in 1.12.0; -1 rows whose kept calculator was itself withdrawn (mortgage-payment-calculator -> home-improvement-loan-payment-calculator); the other 1.10.4 rows are kept |
| `standards_bodies` | 18 | 18 | +0 | no change |
| `standards_citations` | 118 | 89 | -29 | -33 citations (0 by pages retired in 1.12.0), +4 citations |
| `standards_codes` | 22 | 22 | +0 | no change |
| `test_vectors` | 3,748 | 4,192 | +444 | -0 vectors of retired pages not carried to the kept page (the live engine still answers each under the retired slug), +490 new vectors; 102 moved to a new id, 0 restated for new inputs, 40 changed value, 110 rewritten under the same id (other inputs or unit), -3 dropped from kept calculators, -43 of withdrawn calculators (vector_changes) |
| `units` | 137 | 163 | +26 | +26 units, -0 units; new dimensions: energy (units.json of the live API) |
| `vector_changes` | 16 | 788 | +772 | rebuilt against 1.10.4 (it listed the differences from 1.10.1 in 1.10.4) |

The 11 calculators that left the platform had no successor page: `blast-glazing-rating-checker`, `home-equity-loan-calculator`, `home-improvement-loan-payment-calculator`, `loan-to-value-and-deposit-calculator`, `mortgage-affordability-calculator`, `ontario-land-transfer-tax-calculator`, `property-tax-increase-calculator`, `refinance-break-even-calculator`, `rent-vs-buy-calculator`, `uk-commercial-stamp-duty-calculator`, `uk-stamp-duty-calculator`. Their test vectors are listed in `vector_changes` as `calculator-withdrawn`. The full list of title, version, label and default changes is in `checks/compare-1.10.4.json`.

## How this version was checked

`checks/validate.log` holds the dataset's own validation: every table against the counts of the live API, every row's source and unit, the CQB SHA-256 of every edition, every retired address against the live redirect and the engine. One finding is open and stated there: the retired address of `running-cost-to-kwh-calculator` now redirects to a library listing instead of the calculator that replaced it, so the engine's preset for it cannot be compared with the redirect. `checks/selfcheck.log` scores the expected values against themselves (every item must be right). `checks/compare-*.json` record each version against the one before.

## Cite it

> Craft Quantities. *Craft Quantities open data and CraftQuantities-Bench*, version 1.12.0 (2026-12-26). Zenodo. https://doi.org/10.5281/zenodo.25661633

```bibtex
@dataset{craftquantities_open_data_1_12_0,
  author    = {{Craft Quantities}},
  title     = {Craft Quantities open data and CraftQuantities-Bench},
  version   = {1.12.0},
  year      = {2026},
  month     = dec,
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25661633},
  url       = {https://doi.org/10.5281/zenodo.25661633}
}
```

To cite every version at once, use the concept DOI 10.5281/zenodo.24679326. `CITATION.cff` holds the same.

## Licence

The data (`data/`, `jsonl/`, `cqb/`, `manifest.json`, `checks/`) is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: *Craft Quantities, craftquantities.com*. The site's software, its pages, guides, drawings and pictures are not part of this dataset and are not covered by this licence ([terms](https://craftquantities.com/terms/)).
