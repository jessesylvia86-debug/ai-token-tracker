# AI token usage & spend tracker (public copy)

Daily estimates of AI token usage and spend, rebuilt automatically every day.

- Dashboard: https://jessesylvia86-debug.github.io/ai-token-tracker/
- How the estimates are made: https://jessesylvia86-debug.github.io/ai-token-tracker/methodology.html

This repository contains only generated pages. Numbers marked ESTIMATED are derived by the tracker; numbers
marked OBSERVED are reported by the source.

## Data sources and licences

| Source | In this public copy | Licence / reason |
|---|---|---|
| OpenRouter rankings dataset (daily tokens per model) | yes | CC BY 4.0 - reuse and republish with attribution to OpenRouter |
| OpenRouter model catalogue (list prices) | no - not shown in public version | raw list prices come from OpenRouter's model catalogue, which has no stated redistribution licence (OpenRouter Terms s.12); the $ estimates derived from them are this tracker's own work and are shown |
| LiteLLM price list (fallback prices) | yes | MIT licence (used only inside the $ estimates; no price table is published) |
| Epoch AI - AI companies data (revenue run-rates, usage) | yes | CC BY 4.0 - credit Epoch AI |
| US Census Bureau BTOS (business AI use) | yes | US federal government work, public domain |
| Curated provider disclosures (reference/anchors.csv) | yes | individual facts from public company releases, filings and press, each cited with a link to its source (Ramp rows excepted - see below) |
| Ramp AI Index via FRED (business adoption) | no - not shown in public version | Ramp AI Index data is copyrighted by Ramp Business Corporation (FRED: 'Citation required'); FRED's terms require the owner's permission for use beyond personal use and Ramp's page grants no reuse licence |
| Ramp AI Index page snapshot (spend per employee, share of spend, token-spend shares, realised $/token) | no - not shown in public version | Ramp AI Index data is copyrighted by Ramp Business Corporation (FRED: 'Citation required'); FRED's terms require the owner's permission for use beyond personal use and Ramp's page grants no reuse licence |

Attribution: Source: OpenRouter (openrouter.ai/rankings), CC BY 4.0. Epoch AI, "Data on AI companies"
(epoch.ai), CC BY 4.0. US Census Bureau, Business Trends and Outlook Survey (public domain). LiteLLM price
list (MIT). Company figures are cited individually on the dashboard with links to their sources.
