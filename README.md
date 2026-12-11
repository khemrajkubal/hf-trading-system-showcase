# Quantitative Backtesting System Showcase — AI-Driven NSE Research & Analytics Platform

> **Showcase / Case Study Repository** — Architected and built by **Khemraj Kubal** using AI-assisted quantitative engineering, high-speed columnar data pipelines, and Model Context Protocol (MCP) tooling.  
> *Note: Strategy implementations, alpha signals, and raw market datasets are kept in a private repository to protect proprietary research and intellectual property.*

---

## Project Overview
An end-to-end **Indian Markets Quantitative Backtesting & Market Data Platform** built for the **National Stock Exchange (NSE)** covering **15+ years (2011–2026)** of cash equities (Nifty 500) and Equity/Index Futures & Options (F&O) derivatives.

The system was engineered to bridge the gap between raw multi-year market archives and institutional-grade strategy evaluation—combining **sub-second DuckDB/Parquet analytics**, **survivorship-bias-free universe tracking**, **AI-native MCP broker integration**, and **interactive portfolio diagnostics**.

---

## Key Capabilities & Engineering Highlights
- **Survivorship-Bias-Free Data Lake (2011–2026):** Automated ingestion and normalization of split/bonus-adjusted NSE cash equities, continuous F&O futures series (with volume, open interest, and lot sizes), historical NSE F&O Bhavcopy archives, and point-in-time F&O membership calendars across 224+ underlyings.
- **Sub-Second Columnar Query Engine:** Snappy-compressed, partitioned **Apache Parquet** storage paired with an embedded **DuckDB** query layer for rapid historical scans, multi-year option chain lookups, and portfolio-level timeseries aggregation.
- **AI-Native Broker & Pipeline Integration (MCP):** Custom **Zerodha Kite Connect Model Context Protocol (MCP 2.x)** stdio server exposing authenticated broker, margin, holding, and market-data workflows directly to AI coding/research agents.
- **Iterative Regime-Aware Simulation Architecture:** Modular backtesting engine designed for controlled hypothesis testing across strategy generations—progressing from baseline swing models to index-filtered regime gating and India VIX-adaptive exposure and volatility-shock management.
- **Interactive Analytics & Tearsheets:** Automated HTML master dashboards, strategy-vs-benchmark equity curves, underwater drawdown charts, yearly alpha matrices, and trade-level explorers for rapid post-backtest diagnostics.

---

## Architecture & Tech Stack
| Layer | Implementation |
|---|---|
| **Data Engineering** | Python, Pandas, PyArrow, Snappy-compressed Apache Parquet |
| **Analytical Engine** | Embedded DuckDB SQL query manager (`read_parquet` multi-partition scans) |
| **Broker & AI Tooling** | Zerodha Kite Connect API + custom MCP 2.x stdio server |
| **Simulation & Risk** | Modular Python backtesting engine, point-in-time F&O calendar filtering, VIX regime gating |
| **Reporting & Visuals** | Programmatic HTML interactive dashboards, tradebook analytics, and drawdown tearsheets |

---

## Intellectual Property & Access Notice
This repository is published strictly as a **portfolio showcase** for technical review by hiring managers, collaborators, and engineering teams.  
**All Rights Reserved** — see [`LICENSE`](./LICENSE). No strategy source code, proprietary logic, or datasets are included here, and no part of this repository's content or architecture may be copied, reused, or distributed without explicit written permission.
