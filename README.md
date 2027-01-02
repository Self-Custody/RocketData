# RocketData

**Sub-10ms, `mmap`-backed time-series REST API for the Stellar (XLM) blockchain — built for AI agents, trading bots, and data visualizations.**

[![Live Preview](https://img.shields.io/badge/Live_Preview-v0.0.1-00D1FF)](https://rocketdata.cryptops.exchange)
[![OpenAPI 3.0.1](https://img.shields.io/badge/OpenAPI-3.0.1-00F5D4)](https://rocketdata.cryptops.exchange/RocketDataRest.yaml)
[![Swagger Lab](https://img.shields.io/badge/Swagger_UI-%2Flab-7FE82A)](https://rocketdata.cryptops.exchange/lab)

> **Repository Scope Notice:** This public repository currently hosts the **RocketData OpenAPI 3.0.1 specification (`RocketDataRest.yaml`)**, architecture overview, and verified `v0.0.1` benchmarks. Full backend engine and ingestion source code will be released open-source (**MIT / Apache-2.0**) upon completion of **Tranche #3** of our planned **Stellar Community Fund (SCF #47 — Open Track)** build roadmap.

---

## Live Public Preview (`v0.0.1`)

The public preview indexes **Stellar Mainnet** `XLM / USDC` (`1M`, `1H`, `1D` at `resolution=1`), syncing live to the current minute:

- **Project Portal & Interactive Data Visualization:** https://rocketdata.cryptops.exchange
- **Interactive Swagger UI:** https://rocketdata.cryptops.exchange/lab
- **OpenAPI Specification:** https://rocketdata.cryptops.exchange/RocketDataRest.yaml
- **Health Check:** https://rocketdata.cryptops.exchange/health

### Quick `curl` Example
```bash
curl -s "https://rocketdata.cryptops.exchange/trade_aggregations?aggregation_type=Close,VWAP&period=3600&resolution=1&base_asset_type=native&counter_asset_type=credit_alphanum4&counter_asset_issuer=GA5ZSEJYB37JRC5AVCIA5MOP4RHTM335X2KGX3IHOJAPP5RE34K4KZVN&counter_asset_code=USDC&order=desc&limit=10"
```

### Verified Sample Response (`2026-06-22` Window, `823 bytes`)
```json
{
  "info": {
    "status": "Retrieved and formatted 20 metric values across 10 intervals in 0.00997739 seconds.",
    "starting": "2026-06-22T16:00:00Z",
    "ending": "2026-06-23T01:00:00Z"
  },
  "records": {
    "2026-06-22T16:00:00Z": { "Close": "0.2070720", "VWAP": "0.2070961" },
    "2026-06-22T17:00:00Z": { "Close": "0.2076529", "VWAP": "0.2077097" },
    "2026-06-22T18:00:00Z": { "Close": "0.2038256", "VWAP": "0.2061156" },
    "2026-06-22T19:00:00Z": { "Close": "0.2040782", "VWAP": "0.2043930" },
    "2026-06-22T20:00:00Z": { "Close": "0.2046158", "VWAP": "0.2042853" },
    "2026-06-22T21:00:00Z": { "Close": "0.2040507", "VWAP": "0.2041009" },
    "2026-06-22T22:00:00Z": { "Close": "0.2030505", "VWAP": "0.2028776" },
    "2026-06-22T23:00:00Z": { "Close": "0.2028302", "VWAP": "0.2023855" },
    "2026-06-23T00:00:00Z": { "Close": "0.2013411", "VWAP": "0.2012988" },
    "2026-06-23T01:00:00Z": { "Close": "0.2001547", "VWAP": "0.2000231" }
  }
}
```

---

## Why RocketData?

As Stellar transitions developers off Horizon’s legacy indexed APIs toward **Stellar RPC**, **Galexie**, and **Hubble**, real-time market consumers face a gap:
- **Stellar RPC** serves live ledger and contract state, not historical aggregated time-series data.
- **Hubble** is a batch data warehouse SQL environment, not a sub-10ms REST API for trading bots or AI agents.
- **Horizon’s** `/trade_aggregations` carries verbose HAL+JSON overhead, fixed intervals, and is not designed around Soroban AMM pools (`C...` contracts) or LLM token efficiency.

RocketData is purpose-built for fast range reads on Stellar time-series data:
- **Zero-copy `mmap` binary storage:** Pre-allocated, dynamically expanded disk arrays of fixed-stride 16-byte `(timestamp, 64-bit IEEE 754 double)` records—no SQL query planner or ORM overhead.
- **Selective field projection (`aggregation_type`):** Ask for `Close,VWAP` and receive only those fields as precision-safe 7-decimal strings.
- **Canonical Mainnet completeness:** Unfiltered ledger trade aggregation across Classic SDEX (via Galexie / Stellar Core) and pool-scoped Soroban AMMs (via Stellar RPC, normalizing `0–18` SEP-41 `decimals()` to 7-decimal market precision at ingestion).

---

## Architecture Overview

```mermaid
flowchart TD
    A["Stellar Mainnet"] -->|"Phase 1: Horizon + Galexie / Core SDEX"| B["Ingestion & Normalization Worker"]
    A -->|"Phase 2: Stellar RPC + Soroban AMMs"| B
    B -->|"Append timestamp + observation"| C[("mmap Contiguous Binary Files")]
    C -->|"Zero-copy range reads"| D["RocketData REST API Engine"]
    D --> E["Gateway: Rate Limiter & Auth"]
    I["Post-Launch Phase 4: x402 v2 Hook"] -.->|"Sustains public infra post-Tranche 3"| E
    E --> F["Trading Bots"]
    E --> G["AI Agents (OpenAPI / llms.txt)"]
    E --> H["Data Visualizations & Portal"]
```

- **Storage Footprint:** Each hourly (`1H`) aggregate (`Open`, `High`, `Low`, `Close`, `Volume`, `VWAP`) spans 6 files (the `mmap` binary data file plus aggregate code, configuration, and state). Files start compact and expand dynamically before reaching 75% occupancy; after several resizes while backfilling ~1.7 years of Mainnet `XLM / USDC` data, each hourly aggregate currently occupies **~1 MB total** on disk—with its `mmap` binary file currently sized at **~698 KiB** (`44,626` 16-byte slots, ~5 years of total headroom) and **~30%+ (~1.7 years)** populated.
- **Network Scope:** Indexes **Stellar Mainnet** exclusively across grant milestones (Private Staging → Public Beta → Production) since Testnet resets quarterly without real DEX depth; the Tranche #3 open-source release will support configurable network passphrases for local/CI testing.

---

## Verified MVP Benchmarks (`RocketData/0.0.1`)

Measured on an **AMD Ryzen 5 7430U (16 GB RAM, NVMe SSD)** over local LAN (`10.87.170.216:8030`) vs. Public Horizon (`https://horizon.stellar.org`):

| Endpoint / Query | Records Returned | Payload Size | Internal Retrieval & Format | Total HTTP Time |
| :--- | :--- | :--- | :--- | :--- |
| **RocketData `v0.0.1`** (`limit=10`) | 10 intervals (20 values) | **823 bytes** | **9.98 ms** | 21.6 ms *(Local LAN)* |
| **RocketData `v0.0.1`** (`limit=200`) | 200 intervals (400 values) | **12,984 bytes** | **11.49 ms** | 35.5 ms *(Local LAN)* |
| **Public Horizon** (`limit=10`, same window) | 10 intervals (all HAL+JSON fields) | **6,616 bytes** | — | 1,046.2 ms *(Public Internet)* |

- **87.6% smaller payload (8.0× reduction)** vs. Horizon for the identical 10-hour `XLM / USDC` window.
- **Flat retrieval scaling:** Increasing output **20×** (20 → 400 metric values) adds only **1.51 ms** (`9.98 ms` → `11.49 ms`) server-side.
- **Concurrent load (`hey -n 200 -c 10 -H "Accept: application/json"`):** `200 / 200` `HTTP 200 OK` | **1,016.9 req/sec** | Fastest **4.1 ms** | p50 **7.5 ms** | p90 **8.6 ms** | p95 **34.7 ms** | p99 **52.8 ms**.

---

## 6-Month Build Roadmap (SCF #47 — Open Track)

- **Tranche #1 (Months 1–2) — Private Staging MVP & Classic Galexie Ingestion:** Staging `GET /trade_aggregations` (`1M`, `1H`, `1D` at `resolution=1`), direct Galexie / Stellar Core Classic SDEX ingestion adapter, standardized error responses, Swagger portal & benchmarks.
- **Tranche #2 (Months 3–4) — Public Beta, Soroban AMM Ingestion, Rollup Engine & Security:** Stellar RPC + pool-scoped Soroban (`C...`) AMM indexing with SEP-41 `decimals()` normalization, dynamic **`period × resolution` (1–200×) rollup aggregation** (e.g., `3M`, `21M`, `6H`, `10D`), `/spread_aggregations`, `/network_aggregations`, `/assets/top_pairs`, `llms.txt` + gateway rate-limiter/auth middleware, and SCF STRIDE Threat Model & Monitoring Plan.
- **Tranche #3 (Months 5–6) — Production Mainnet, Instrument Management & Open Source:** `POST /instruments` (admin) & `GET /instruments` (public catalog), hard `end_time` upper-bound enforcement + cursor pagination for multi-year backtesting, 3 Python/TS reference starters (including a data visualization starter), and **full open-source release (MIT / Apache-2.0)**.
- **Post-Launch (Phase 4) — Sustainable Public Instance:** Activate **x402 v2 micro-transactions on Stellar** (`ExactStellarScheme` / SEP-41 USDC) on the gateway’s pre-built auth hook to sustainably fund public hosting alongside a rate-limited free tier.

---

## Team

- **Scott Sieffert — Lead Developer & Creator:** 10+ years building blockchain applications and integrations; involved with Stellar since inception (and Ripple prior); built a source-modified Stellar Core fork (**Cryptops COE** — Testnet ~8 years ago, with a live Mainnet API portal running for 5+ years at [`horizon.cryptops.exchange`](https://horizon.cryptops.exchange)); prior IoT time-series data analysis and visualization engineering. **RocketData** is built specifically for the **Stellar (XLM)** blockchain.
- **Mery Meza — Frontend & API Experience Lead:** 3+ years administering websites and APIs; leads the web portal, interactive documentation and data visualizations, and API frontend developer experience.
