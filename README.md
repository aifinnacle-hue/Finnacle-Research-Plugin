# Finnacle Research Automation

> **Curated by Vastav Parikh & Yash Master for Finnacle Shah Classes.**  
> Intellectual property of Finnacle Institute. © 2026 Finnacle Institute. All rights reserved. See [LICENSE](LICENSE).

A buy-side equity research toolkit for Indian (BSE/NSE) listed companies, by Finnacle Institute. It bundles 12 skills in three stages: sourcing the documents, analysing the business, and valuing it.

## Skills

### Sourcing
| Skill | What it does |
|---|---|
| `equity-doc-sourcing-llama` | Finds and downloads annual reports, concall transcripts and investor presentations for a company and its peers, and converts them to Markdown through the LlamaParse connector. |
| `youtube-transcript-sourcing` | Finds management interviews, earnings-call and industry videos on chosen YouTube channels, transcribes them through HappyScribe and saves them as Markdown. |
| `valuepickr-scraper` | Generates a script that downloads full ValuePickr forum threads as clean Markdown. |
| `telegram-ic-report-sourcing` | Finds initiating-coverage broker reports for a company in your own Telegram Desktop channel exports, and converts them to Markdown through the LlamaParse connector. |

### Business analysis
| Skill | What it does |
|---|---|
| `business-model-value-chain` | Explains how the business works: product, industry chain, sizing and value chain. |
| `industry-master-sheet` | Period-flexible historical and peer comparison of financial and operating metrics. |
| `return-matrix` | Buy-side P&L, margin and capital-efficiency analysis (turnover, working capital, DuPont ROE, ROCE, ROIC). |
| `management-analysis` | Management quality, guidance credibility, capital allocation and governance scorecard. |
| `short-investment-thesis-v2` | A 5–7 page note to decide whether a company deserves a deep dive or should be avoided. |

### Valuation
| Skill | What it does |
|---|---|
| `short-dcf` | Two-approach DCF (exit multiple and perpetuity) linked to an existing forecast workbook. |
| `implied-multiple-v2` | Implied P/E or EV/EBITDA using the EVA / franchise-value framework. |
| `exit-multiple-return` | Holding-period return at an exit multiple, with a multiple × growth sensitivity grid. |

## Connectors and tools this plugin uses (not included)

This plugin declares **no MCP servers or connectors of its own**. Some skills use the outside connectors and tools below, which you add and sign in to yourself in Claude. The plugin installs none of them, and the skills work without the optional ones.

| Connector or tool | Required or optional | Used by |
|---|---|---|
| **LlamaParse** connector (LlamaIndex) | Required | `equity-doc-sourcing-llama`, `telegram-ic-report-sourcing` |
| **HappyScribe** connector | Required | `youtube-transcript-sourcing` |
| **Claude in Chrome** (browser extension) | Required | `youtube-transcript-sourcing` (reading a channel's search results) |
| **Claude in Chrome** or the built-in browser | Optional | `equity-doc-sourcing-llama`, `short-investment-thesis-v2` (reading Screener.in pages as shown) |
| **Bull AI** connector | Optional | `short-investment-thesis-v2` (company documents and guidance) |
| **Telegram Desktop** (app, not a connector) | Required | `telegram-ic-report-sourcing` (you export channels you belong to) |

This plugin ships with **no API keys, tokens or account details**, and no skill asks for one or reads one from your machine. Skills never try to get around a website's restrictions: if a site refuses a download, they use another official source or ask you for the file.

If a connector isn't connected, the skill stops and tells you which one to connect. Never paste a key into chat.

LlamaParse is billed per page by LlamaIndex to your own account. Annual reports are routed to the higher-cost tier, and each skill confirms the document list with you before it parses anything.

## Third-party services and what they receive

Finnacle Institute runs no server: nothing is sent to or kept by Finnacle. Some skills send data to the services below, always through a connector signed in to **your own** account.

| Service | Skills | What is sent |
|---|---|---|
| LlamaCloud (LlamaParse) | `equity-doc-sourcing-llama`, `telegram-ic-report-sourcing` | Public company documents (annual reports, concall transcripts, presentations, broker reports) uploaded for PDF-to-Markdown conversion |
| HappyScribe | `youtube-transcript-sourcing` | Links to public YouTube videos, for transcription |
| Bull AI | `short-investment-thesis-v2` (optional) | Company names and search queries, to retrieve public filings |
| Telegram | `telegram-ic-report-sourcing` | Nothing. You export channels yourself in Telegram Desktop and give Claude the export |

Other skills only read public pages (BSE, NSE, Screener.in, ValuePickr, YouTube, company websites) and send no user data to them. No skill collects personal data.

## Requirements and limits

- **Screener.in** — `short-investment-thesis-v2` reads trend data from Screener.in pages.
- **Existing model** — `short-dcf`, `implied-multiple-v2` and `exit-multiple-return` work on a company model workbook you already have.
- **No bundled code** — the plugin contains only instructions (Markdown) and an icon. `valuepickr-scraper` generates a script you run on your own machine; it reads no credentials.
- **Research use only** — outputs are analytical aids for research and education, not investment advice.

## Suggested workflow

1. Source documents for the company and its peers (Sourcing skills).
2. Run `business-model-value-chain` → `industry-master-sheet` → `return-matrix` → `management-analysis`, or `short-investment-thesis-v2` for a quick screen.
3. Value it with `short-dcf`, `implied-multiple-v2` and `exit-multiple-return`.
