# FinzTrack 📈 — Local Mobile Portfolio Tracker

[![Version](https://img.shields.io/badge/version-1.9.0-emerald.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS-blue.svg)](#)
[![Privacy](https://img.shields.io/badge/privacy-100%25%20Offline-green.svg)](PRIVACY_POLICY.md)
[![Guide](https://img.shields.io/badge/manual-Review%20%26%20Guide-purple.svg)](REVIEW_AND_USER_GUIDE.md)
[![License](https://img.shields.io/badge/license-Proprietary-slate.svg)](#)

**Stack:** Expo SDK 58 · React Native 0.88.2 · React 19.3 · TypeScript 6.0 · NativeWind v4 · SQLite (`expo-sqlite` WAL Mode)

FinzTrack is a high-performance, privacy-first portfolio tracker built for mobile devices (**Android** and **iOS**). It empowers users to track stock holdings, mutual funds, dividends, corporate actions, other gains/losses (interest, taxes, charges), Financial Year tax summaries, and cash balances completely offline. All computations—including FIFO ledger matching, corporate action cost-basis re-allocations, bank interest estimation, and Newton-Raphson/Bisection XIRR calculations—run directly on-device with zero cloud dependencies.

---

## 📲 App Download & Installation

You can download the compiled standalone Android application directly from GitHub Releases:

- 📦 **Latest Release**: [**Download FinzTrack v1.9.0 APK**](https://github.com/gayandip/finztrack/releases/tag/v1.9.0)
- 📖 **Comprehensive App Review & User Manual**: [**Read the Full Guide**](REVIEW_AND_USER_GUIDE.md)

> [!NOTE]
> FinzTrack is built as a self-contained local-first mobile app. It requires **zero account creation** and **no cloud sign-in**. All your portfolio data is stored privately on your phone's native SQLite database (`finztrack.db`).

---

## 🖼️ App Preview & Interface

| Dashboard Overview | Stock Holdings | Mutual Funds | History & Tax Summary | Logs & Config |
|:---:|:---:|:---:|:---:|:---:|
| <img src="media/screenshot_dashboard.jpg" width="155" alt="Dashboard" /> | <img src="media/screenshot_stocks.jpg" width="155" alt="Stocks" /> | <img src="media/screenshot_mf.jpg" width="155" alt="Mutual Funds" /> | <img src="media/screenshot_history.jpg" width="155" alt="History" /> | <img src="media/screenshot_config.jpg" width="155" alt="Config" /> |

---

## 🚀 Key Features & Highlights

### ⚡ What's New in Version 1.9.0
* **Financial Year Tax & Gains Summary (`TaxSummaryModal`)**:
  * Interactive **Calc Tax** modal in **History > Booked P&L** with Financial Year (`01 Apr – 31 Mar`) switching, Short-Term (STCG) and Long-Term (LTCG) breakdowns, STT vs Excl. STT claimable charges, Dividends, Other G/L, Quarter-Wise (Q1–Q4) breakdown table, and one-tap CSV export (`Finztrack_Tax_FYxx.csv`).
  * Configurable `ltcg_days_threshold` (default: `365` days) in **Logs & Config > App Configs**.
* **Unified Other Gains, Losses & Bank Interest Estimator**:
  * Upgraded legacy One-Time Charges to a unified `other_gains_losses` ledger supporting **Charge** (`-`), **Interest** (`+`), **Tax** (`-`), and **Other** (`+/-`) entries with type pills, CY/FY filters, and SQL-backed year totals.
  * Built-in **Bank Interest Estimator** (`InterestEstimatorModal`) reconstructs daily cash balances from `performance_logs` and cash-impacting events over custom date ranges and rates, letting you log estimated interest in one tap.
* **Search, Sort & Smooth Mobile Navigation**:
  * Added reusable `SearchModal`, `SearchIconButton`, `SortIconButton`, and `SortToggleButton` controls across Stock Holdings, Active Trades, Dividends, Mutual Fund Holdings, MF Transactions, Booked P&L, Archive Trades, and Archive Dividends.
  * Added **horizontal swipe navigation** across the 5 main tabs (`Dashboard`, `Stocks`, `Mutual Funds`, `History`, `Log & Config`) and an Android root back-press **Exit Confirmation Modal** (`ConfirmExitModal`) that flushes SQLite WAL state cleanly before exit.
* **Analytics, 1-Year XIRR Guard & Stability Upgrades**:
  * **Dashboard > Analytics** now features dual **Current Value** & **Invested Capital** allocation bars, **Max Profit / Max Loss**, **Reward/Risk Ratio**, **Edge (Profit Factor)**, and a **4-tier Win Rate** grid (`Win >=0%`, `Good >=10%`, `Big >=15%`, `Big+ >=20%`).
  * **1-Year XIRR Guard**: Cash flows spanning `<= 365` days return exact Absolute Return % immediately, preventing short-term compounding spikes and skipping polynomial iterations.
  * **Deferred Cold-Start & SQLite WAL**: Post-paint database initialization (`initDb(true)`), `WAL` journal mode with 8MB cache and 23 query indexes, plus built-in **Demo Dummy Data** mode (11-table sample portfolio) and **10** rolling silent auto-backups with 64-bit FNV-1a change detection.
  * **Expo SDK 58 Upgrade**: Built on Expo SDK 58, React Native `0.88.2`, React `19.3.0`, TypeScript `6.0`, Reanimated `4.7.1`, and React Compiler enabled.

### 📊 Core Portfolio Engine & Capabilities
* **100% Privacy & Local Storage**: Powered by SQLite (`expo-sqlite`), keeping financial records entirely on-device. Zero cloud uploads, zero external telemetry.
* **Corporate Actions Engine**: Atomic transactional execution with **Live Impact Preview** supporting:
  * **Stock Splits & Reverse Splits**: Adjusts holding quantities and per-share cost basis seamlessly.
  * **Bonus Issues**: Allocates free bonus shares while preserving original tax acquisition dates.
  * **Demergers**: Dual cost allocation between parent and spin-off entities based on regulatory cost ratios, preserving Nifty benchmark prices.
  * **Mergers & Swaps**: Converts target stock positions into acquiring stock positions with swap ratios, preserving trade history and dividends.
* **Benchmark Returns & USD-Adjusted Nifty**:
  * Multi-period **Returns Comparison** card comparing **Nifty 50** (`^NSEI`), **Nifty (USD)** (`USDINR=X`), **Total XIRR**, and **XIRR (USD)** across 1y, 2y, 3y, 5y, 7y, and 10y trailing periods, backed by incremental SQLite range caching.
* **Batch Price & NAV Updater**:
  * `UpdateHoldingsPricesModal` lets you edit all stock LTPs and mutual fund NAVs inline in one searchable modal without waiting for external APIs.
* **Custom Grouping & Concentration Limits**:
  * Batch assign **Market Cap** tiers (`Large Cap`, `Mid Cap`, `Small Cap`) and custom **Sector** groups with visual weightage badges (`green`/`yellow`/`orange`/`red` thresholds) across Stocks and Mutual Funds.
* **Mutual Fund Smart Calculators**:
  * Integrated `⚡ Calc` helpers for NAV, Units, and Stamp Duty (`mf_entry_load`), 1-tap **Redeem All**, and live AMFI scheme search via `MFAPI.in`.
* **Booked P&L 16-Criteria Sorting & Filtering**:
  * Sort realized trades by 16 criteria (Sell/Buy Date, Net/Gross P&L %, Net/Gross P&L Amount, CAGR/XIRR, Symbol A–Z/Z–A) and filter by Asset Type (`ALL`, `STOCK`, `MUTUAL_FUND`), Result (`ALL`, `PROFIT`, `LOSS`), CY/FY period, or symbol search.
* **On-Device PDF Contract Note Parser**:
  * Imports ISIN-format broker contract notes (e.g., Zerodha) via an isolated local `PDF.js` WebView. Features an interactive verification editor (`ConfirmParsedTradesModal`) with strict date guards (`isValidDisplayDate`, `isFutureDate`), editable quantities, ISINs, charges, and STT before saving.
* **Advanced Mathematical Engines**:
  * **FIFO (First-In, First-Out)** ledger matching for BUY/SELL lots, same-day intraday DP exemption, and single daily DP charge cap.
  * **Newton-Raphson + Bisection XIRR Solver** with 1-Year Absolute Return guard and CAGR fallback.
* **Automated Data Protection & Hardware Keystore**:
  * Silent weekly CSV auto-backups (up to **10** rolling snapshots with FNV-1a deduplication) plus manual CSV export/import across 11 tables.
  * Broker PDF passwords are encrypted using **Android Keystore / iOS Keychain** via `expo-secure-store`.

---

## 🛠️ System Architecture

FinzTrack is architected to be self-sufficient, relying on native SQLite storage, scoped state hooks, and modular financial engines.

```mermaid
graph TD
    subgraph UI Layer
        UI["Expo Router Tabs & Modals<br>(Dashboard, Stocks, Mutual Funds, History, Log & Config)"]
    end

    subgraph State & Logic Layer
        Hooks["Scoped State Hooks<br>(useDashboardState, useStocksState, useMFState, useHistoryState, useConfigLogsState)"]
        Calc["Financial Math Engines<br>(FIFO, Newton-Raphson + Bisection XIRR, Corporate Actions, Interest Estimator, Summary)"]
    end

    subgraph Storage & Security Layer
        DB["Local SQLite Database (WAL Mode)<br>(expo-sqlite / finztrack.db · 13 Tables · 23 Indexes)"]
        SS["SecureStore<br>(Android Keystore / iOS Keychain for PDF Passwords)"]
        FS["expo-file-system & SAF<br>(10 Rolling CSV Auto-Backups, Tax CSVs & Demo Data)"]
    end

    subgraph External & Native Services
        API["Public Price APIs<br>(Yahoo Finance ^NSEI / USDINR=X & MFAPI.in AMFI NAVs — No PII Sent)"]
        WV["Sandboxed WebView<br>(Local PDF.js Contract Note Parser)"]
    end

    UI <-->|State Bindings & Scoped DbScope Listeners| Hooks
    Hooks <-->|Compute FIFO, XIRR, Interest & Corp Actions| Calc
    Hooks <-->|Direct Paginated & Aggregated SQL| DB
    Hooks <-->|Encrypted PDF Password| SS
    Hooks <-->|CSV Export/Import & Snapshots| FS
    Hooks --->|Rate-Limited Public Price Sync| API
    Hooks <-->|On-Device PDF Extraction| WV
```

---

## 🗄️ Database Schema Design

FinzTrack uses 13 local SQLite tables in `finztrack.db` (`PRAGMA user_version = 5`, `PRAGMA foreign_keys = ON`, `WAL` mode) structured for transactional integrity and fast indexed queries.

```text
  ┌──────────────────────────┐         ┌──────────────────────────┐
  │          stocks          │         │       mutual_funds       │
  ├──────────────────────────┤         ├──────────────────────────┤
  │ id (PK)                  │         │ id (PK)                  │
  │ symbol (UQ)              │         │ scheme_code (UQ)         │
  │ name, isin               │         │ name                     │
  │ current_price            │         │ current_nav              │
  │ last_updated             │         │ last_updated             │
  │ cap_category             │         └────────────┬─────────────┘
  │ sector_group             │                      │ 1
  └──────┬─────────────┬─────┘                      │ 0..*
         │ 1           │ 1             ┌────────────▼─────────────┐
         │ 0..*        │ 0..*          │        mf_trades         │
  ┌──────▼───────────┐ │               ├──────────────────────────┤
  │   stock_trades   │ │               │ id (PK), mf_id (FK)      │
  ├──────────────────┤ │               │ trade_type (BUY/SELL)    │
  │ id (PK)          │ │               │ units                    │
  │ stock_id (FK)    │ │               │ total_amount_invested    │
  │ trade_type       │ │               │ charges                  │
  │ quantity, price  │ │               │ trade_date, nifty_price  │
  │ charges, stt     │ │               └──────────────────────────┘
  │ trade_date       │ │
  │ nifty_price      │ │               ┌──────────────────────────┐
  └──────────────────┘ │               │        dividends         │
                       └──────────────►├──────────────────────────┤
                                       │ id (PK), stock_id (FK)   │
                                       │ dividend_per_share       │
                                       │ quantity, payment_date   │
                                       └──────────────────────────┘

  ┌──────────────────────────────────────────────────────────────────────┐
  │                     REALIZED HISTORY & ARCHIVES                      │
  ├──────────────────────────────────────────────────────────────────────┤
  │ booked_pnl: id (PK), symbol, quantity, buy_date, buy_price_avg,      │
  │   buy_total_value, buy_charges, buy_total_bill, sell_date,           │
  │   sell_price, sell_total_value, sell_charges, sell_total_bill,       │
  │   gross_pnl, gross_pnl_percent, dividends_received, net_pnl,         │
  │   net_pnl_percent, cagr, created_at, asset_type, stt                 │
  │ archived_stock_trades: id (PK), booked_pnl_id (FK), symbol,          │
  │   trade_type, quantity, price, charges, stt, trade_date              │
  │ archived_dividends: id (PK), booked_pnl_id (FK), symbol,             │
  │   dividend_per_share, quantity, payment_date                         │
  └──────────────────────────────────────────────────────────────────────┘

  ┌──────────────────────────────────────────────────────────────────────┐
  │                 SNAPSHOTS, CASH LEDGER, CONFIG & CACHES              │
  ├──────────────────────────────────────────────────────────────────────┤
  │ performance_logs: id (PK), log_date (UQ), invested_amount,           │
  │   current_value, cash_position, nifty_portfolio_amount,              │
  │   portfolio_xirr, net_amount_added, interval_profit,                 │
  │   interval_dividend, interval_charges, interval_others               │
  │ other_gains_losses: id (PK), type (CHARGE/INTEREST/TAX/OTHER),       │
  │   amount (signed), entry_date, reason, created_at                    │
  │ settings: key (PK), value                                            │
  │ nifty_prices: date (PK), price     │ usd_inr_prices: date (PK), price│
  └──────────────────────────────────────────────────────────────────────┘
```

> [!TIP]
> Corporate actions (**Split**, **Reverse Split**, **Bonus**, **Demerger**, **Merger**) execute atomically inside `runTransaction` directly across `stocks`, `stock_trades`, `dividends`, and `booked_pnl`—preserving tax dates, charges, STT, and Nifty benchmark history without needing a separate mutation table.

---

## 📱 Performance Statistics & Resource Overhead

| Metric | Profile Value | Note / Explanation |
|---|---|---|
| **RAM Utilization** | ~80 – 120 MB | Low footprint with lazy sub-tab mounting and SQL pagination. Hidden WebView for PDF.js consumes ~15 MB strictly during parsing; SQLite page cache is capped at ~8 MB (`cache_size = -8000`). |
| **Storage Overhead** | ~5 – 12 MB | Database grows linearly (~1.5 KB per trade). Silent auto-backup retains up to **10** rolling CSV snapshot folders, skipping duplicates via 64-bit FNV-1a content hashing. |
| **Startup & CPU** | Deferred Init · <30ms XIRR | Post-paint DB initialization prevents cold-start ANRs. `WAL` mode + 23 indexes keep SQL queries instant; 1-Year XIRR guard bypasses iterative solving for `<= 365`-day spans. |
| **Data Privacy** | 100% On-Device | Fully sandboxed on Android & iOS. Only `INTERNET` permission is declared; zero user metrics or telemetry are transmitted. |

---

## 🔒 Privacy Policy & Data Control

FinzTrack is designed with a **privacy-first, local-only architecture**.
- Read our full [**Privacy Policy**](PRIVACY_POLICY.md).
- Detailed version history is documented in the [**Changelog**](CHANGELOG.md).
- Complete feature review and walkthrough in the [**Review & User Guide**](REVIEW_AND_USER_GUIDE.md).

---

## 📄 License

Proprietary and Confidential. All rights reserved.
