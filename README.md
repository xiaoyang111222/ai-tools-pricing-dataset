---
license: cc-by-4.0
language:
- en
pretty_name: RankedAITool Verified AI Tool Pricing & No-Card Free Tier Dataset
size_categories:
- n<1K
task_categories:
- tabular-classification
- other
tags:
- ai-tools
- saas-pricing
- freemium
- benchmark
- economics
- open-data
configs:
- config_name: default
  data_files:
  - split: train
    path: ai-tools-pricing.csv
---

# RankedAITool Verified AI Tool Pricing & No-Card Free Tier Dataset

Human-verified pricing records for **106 AI tools** across six categories (`image`, `video`, `coding`, `writing`, `research`, `meetings`), paired with **98 dated hands-on free-tier tests** run without entering a credit card.

- **Source & Attribution:** [RankedAITool](https://rankedaitool.com) (`https://rankedaitool.com`)
- **Live Rankings:** [Entry Prices](https://rankedaitool.com/rankings/entry-price) · [Free Tiers](https://rankedaitool.com/rankings/free-tier) · [Annual Discounts](https://rankedaitool.com/rankings/annual-discount)
- **Methodology:** [https://rankedaitool.com/methodology](https://rankedaitool.com/methodology)
- **Snapshot Version:** `2026.12.27` (price checks dated `2026-11-05` to `2026-12-26`; hands-on tests dated `2026-11-27` to `2026-12-26`)
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

---

## Snapshot Overview

| Metric | Value | Notes |
| --- | ---: | --- |
| Total verified tools | **106** | Every row confirmed by a person on the vendor's official pricing page |
| Published tool profile pages | **100** | Live at `https://rankedaitool.com/tools/<slug>` |
| Hands-on no-credit-card tests | **98** | Signed-in or no-login sessions tested without payment details |
| Tools with a usable free tier (`has_free_tier=true`) | **65** (61.3%) | 50 `freemium`, 2 `free`, 13 `usage` / `subscription` with standing free tier |
| Tools without a usable free tier (`has_free_tier=false`) | **41** (38.7%) | Includes paid-only plans, card-walled trials, view-only previews, and zero-credit accounts |
| Median entry price (all flat-rate tools, `n=82`) | **$13.00 / mo** | Includes 1 `$0` free-only row (`pptonline`) to match [rankedaitool.com/rankings/entry-price](https://rankedaitool.com/rankings/entry-price) |
| Median paid entry price (`> $0`, `n=81`) | **$14.00 / mo** | Mean `$17.22/mo`; range `$1.66/mo` (`aivd`) to `$119.00/mo` (`the-cognitive`) |
| Paid entry prices billed yearly | **50 / 81** (61.7%) | 30 billed monthly; 1 unspecified (`hyperwrite`) |
| Tools printing both monthly & yearly entry rates | **55** | Median annual discount **20.2%** (mean **27.4%**; range **10.0%** to **72.1%**) |

### Breakdown by Pricing Model (`N = 106`)

| `pricing_model` | Count | Share |
| --- | ---: | ---: |
| `freemium` | 50 | 47.2% |
| `subscription` | 31 | 29.2% |
| `usage` | 20 | 18.9% |
| `contact_sales` | 3 | 2.8% |
| `free` | 2 | 1.9% |

### Breakdown by Category (`N = 106`)

| `category` | Verified Tools | Hands-On Tested |
| --- | ---: | ---: |
| `image` | 26 | 25 |
| `video` | 21 | 21 |
| `coding` | 17 | 14 |
| `writing` | 15 | 15 |
| `research` | 12 | 12 |
| `meetings` | 11 | 11 |
| *(pricing-only, not yet in category directory)* | 4 | 0 |

> The 4 pricing-only rows (`anthropic-api`, `hyperwrite`, `quillbot`, `writer`) have verified pricing records and official pricing URLs (`price_source_url`), and appear in site-wide price rankings, with empty `category` and `rankedaitool_url` fields.

---

## Files Included

| File | Format | Description |
| --- | --- | --- |
| `ai-tools-pricing.csv` | UTF-8 CSV (LF) | Flat tabular dataset of all 106 tools (20 public fields, sorted by `slug`) |
| `ai-tools-pricing.json` | UTF-8 JSON | Structured release containing `dataset` metadata, summary statistics, all 106 tool objects, and multi-tier `plans` arrays (79 tools with structured plan tiers) |
| `README.md` | Markdown + HF YAML | Dataset card, field dictionary, verification methodology, and citation templates |
| `LICENSE` | Plain text | Creative Commons Attribution 4.0 International (CC BY 4.0) notice |
| `CITATION.cff` | CFF 1.2.0 YAML | Machine-readable citation metadata for GitHub and Zenodo |
| `checksums.sha256` | SHA-256 | Integrity checksums for `ai-tools-pricing.csv` and `ai-tools-pricing.json` |

---

## Schema & Field Dictionary

### Tabular Fields (`ai-tools-pricing.csv` and `tools[]` in `ai-tools-pricing.json`)

| Field | Type (JSON) | Populated | Description |
| --- | --- | ---: | --- |
| `slug` | `string` | 106 / 106 | Canonical lowercase tool identifier matching `rankedaitool.com/tools/<slug>`. |
| `name` | `string` | 106 / 106 | Vendor product name. |
| `category` | `string \| null` | 102 / 106 | Primary directory category: `writing`, `image`, `video`, `coding`, `research`, or `meetings` (`""` / `null` for 4 pricing-only rows). |
| `official_url` | `string \| null` | 102 / 106 | Official vendor homepage URL (`https://`). |
| `price_source_url` | `string` | 106 / 106 | Exact official vendor pricing, plans, or API rate page read during human verification. |
| `rankedaitool_url` | `string \| null` | 100 / 106 | Live RankedAITool profile page URL when a dedicated page is published (`""` / `null` for 6 tools without standalone pages). |
| `pricing_model` | `string` | 106 / 106 | One of `freemium`, `subscription`, `usage`, `free`, or `contact_sales`. |
| `has_free_tier` | `boolean` | 106 / 106 | `true` only if the vendor offers a standing `$0` plan that works in practice; `false` for paid-only tools, card-walled trials, view-only previews, and zero-credit free accounts. |
| `price_from_usd` | `number \| null` | 82 / 106 | Lowest flat monthly price in USD printed on the vendor's pricing page (`0` for `pptonline`; empty/`null` for `usage`, `contact_sales`, or `free` without a numeric price). |
| `billing_period` | `string \| null` | 100 / 106 | Billing basis for `price_from_usd`: `year` (per-month equivalent of annual billing), `month` (billed monthly), `usage` (pay-per-use / credit packs), or empty/`null`. |
| `entry_plan_name` | `string \| null` | 79 / 106 | Name of the lowest paid tier on the vendor's page (e.g., `Pro`, `Starter`, `Basic`; empty/`null` for usage-only, free-only, contact-sales, or pricing-only rows). |
| `entry_monthly_usd` | `number \| null` | 55 / 106 | Undiscounted monthly-billing rate (USD) for the entry plan, populated when the vendor prints both monthly and yearly rates with a positive annual discount. |
| `entry_yearly_per_month_usd` | `number \| null` | 55 / 106 | Per-month equivalent (USD) under annual billing for the entry plan (same 55-tool subset). |
| `annual_discount_pct` | `number \| null` | 55 / 106 | Percentage saved by paying annually: `round((1 - entry_yearly_per_month_usd / entry_monthly_usd) * 100, 1)`. |
| `price_note` | `string \| null` | 104 / 106 | Human-written summary of entry pricing, billing terms, promotional caveats, and free-tier quotas as observed on `last_verified_at`. |
| `last_verified_at` | `string` (`YYYY-MM-DD`) | 106 / 106 | Date a human editor confirmed the pricing fields on `price_source_url`. |
| `platforms` | `string` (CSV) / `string[]` (JSON) | 102 / 106 | Supported platforms (`Web`, `macOS`, `Windows`, `Linux`, `iOS`, `Android`, `API`). |
| `hands_on_tested` | `boolean` | 106 / 106 | `true` for the 98 tools with a completed hands-on no-credit-card check. |
| `hands_on_at` | `string \| null` (`YYYY-MM-DD`) | 98 / 106 | Date the hands-on no-card session was conducted. |
| `hands_on_note` | `string \| null` | 98 / 106 | First-hand 60–100 word factual note recording sign-up requirements, starting credits, test output, watermarks, download locks, or paywalls encountered without entering payment details. |

### Additional Structured Field in `ai-tools-pricing.json`

Each object in `tools[]` also contains `plans` (populated for 79 tools that publish structured plan tiers; empty array `[]` for usage-only, free-only, contact-sales, and the 4 pricing-only rows):

```json
{
  "name": "Pro",
  "monthly_usd": 30,
  "yearly_per_month_usd": 12,
  "details": "2,000 AI prompts a month, full-sentence rewrites, plagiarism detection"
}
```

---

## Verification & Hands-On Testing Methodology

All records follow the published editorial rules at [https://rankedaitool.com/methodology](https://rankedaitool.com/methodology):

1. **Primary-source pricing only:** Every price is read directly by a person from the vendor's official pricing or plans page (`price_source_url`), never copied from third-party directories, review blogs, or press articles.
2. **Entry price definition:** `price_from_usd` records the lowest flat monthly USD price for a self-serve paid plan. Where a vendor prints a lower per-month rate for annual billing, that figure is recorded and flagged with `billing_period = "year"`. Academic-only pricing (e.g., Elicit Academic) is noted in `price_note` and `plans`, while the institution-wide / industry list rate is used for `price_from_usd`. Usage-based (`usage`), free-only (`free`), and `contact_sales` tools are excluded from paid flat-rate medians.
3. **Strict free-tier standard (`has_free_tier`):** A tool is marked `has_free_tier = true` only when a standing `$0` plan exists and works in practice. Free trials that convert to paid plans, one-time signup credits without a listed free plan, view-only previews that cannot be exported, and "free" accounts that open with `0` usable credits (such as Runway, Pika, Ideogram, and MAGI-2 AI in our tests) are marked `has_free_tier = false`.
4. **No-credit-card hands-on protocol:** For each of the 98 tested tools, a person accessed the product as a new visitor or via a fresh account under one strict rule: **never enter credit card or payment details**. Where the product allowed real generation or execution, we ran a concrete task and recorded exact credit burn, output specs, watermark status, and export limits. Where the product demanded a card at Stripe checkout, opened at zero credits, refused personal email, paused sign-ups, required phone/SMS verification or forced OAuth/desktop install, or failed with errors, we stopped and recorded the exact wall in `hands_on_note`.
5. **Freshness policy:** On RankedAITool, pricing rows remain eligible for live rankings for **90 days** after `last_verified_at` and remain in the directory for **180 days**. Automated price-change monitors can flag potential changes, but only a human verifying the official page updates `last_verified_at`.
6. **Independence:** Paid placement is not sold, and affiliate relationships never enter into pricing fields, free-tier classifications, or rankings. This public dataset contains zero internal or affiliate tracking fields.

---

## Quick Usage Examples

### Python (`pandas`)

```python
import pandas as pd

df = pd.read_csv("ai-tools-pricing.csv")
print(f"Rows: {len(df)}, Hands-on tested: {df['hands_on_tested'].sum()}")

paid = df[df["price_from_usd"].notna() & (df["price_from_usd"] > 0)]
print("Median paid entry price (USD/mo):", paid["price_from_usd"].median())
print("\nTools by category and free tier:")
print(pd.crosstab(df["category"].fillna("pricing-only"), df["has_free_tier"]))
```

### Python (`json`)

```python
import json

with open("ai-tools-pricing.json", encoding="utf-8") as f:
    data = json.load(f)

print(data["dataset"]["summary_statistics"])
yearly_discounts = [
    (t["name"], t["annual_discount_pct"])
    for t in data["tools"]
    if t["annual_discount_pct"] is not None
]
for name, pct in sorted(yearly_discounts, key=lambda x: -x[1])[:5]:
    print(f"{name}: {pct}% off annual billing")
```

---

## License, Attribution & Citation

This dataset is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)** (`https://creativecommons.org/licenses/by/4.0/`).

You are free to copy, redistribute, chart, transform, and build upon this dataset for any purpose—including journalism, research, benchmarks, and commercial products—provided you give appropriate credit to **RankedAITool** with a link back to **[https://rankedaitool.com](https://rankedaitool.com)**.

### Recommended Attribution Line

> Data source: [RankedAITool Verified AI Tool Pricing Dataset](https://rankedaitool.com/rankings/entry-price) (CC BY 4.0).

### BibTeX

```bibtex
@dataset{rankedaitool_pricing_2026_12,
  author       = {{RankedAITool Editorial Team}},
  title        = {{RankedAITool Verified AI Tool Pricing \& No-Card Free Tier Dataset (106 Tools)}},
  month        = dec,
  year         = 2026,
  version      = {2026.12.27},
  publisher    = {RankedAITool},
  url          = {https://rankedaitool.com/rankings/entry-price},
  license      = {CC-BY-4.0}
}
```

---

## Corrections & Contact

AI tool prices and free-tier quotas change frequently. Always verify current terms on the vendor's official pricing page before purchasing.

To report a price change or correction, email **hello@rankedaitool.com** with the product name, official URL, and pricing page URL.
