# FinzTrack 📈 — Local Mobile Portfolio Tracker

[![Version](https://img.shields.io/badge/version-1.8.0-emerald.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS-blue.svg)](#)
[![Privacy](https://img.shields.io/badge/privacy-100%25%20Offline-green.svg)](PRIVACY_POLICY.md)
[![Guide](https://img.shields.io/badge/manual-Review%20%26%20Guide-purple.svg)](REVIEW_AND_USER_GUIDE.md)
[![License](https://img.shields.io/badge/license-Proprietary-slate.svg)](#)

FinzTrack is a premium, high-performance, and privacy-first portfolio tracker designed exclusively for mobile devices (**Android** and **iOS**). It empowers users to track stock holdings, mutual funds, dividends, corporate actions, portfolio charges, and cash balances completely offline. All computations—including FIFO ledger matching, corporate action cost basis re-allocations, and Newton-Raphson XIRR calculations—happen directly on-device with zero cloud dependencies.

---

## 📲 App Download & Installation

You can download the compiled standalone Android application directly from GitHub Releases:

- 📦 **Latest Release**: [**Download FinzTrack v1.8.0 APK**](https://github.com/your-username/finztrack/releases/tag/v1.8.0)
- 📖 **Comprehensive App Review & User Manual**: [**Read the Full Guide**](REVIEW_AND_USER_GUIDE.md)

> [!NOTE]
> FinzTrack is built as a self-contained local-first mobile app. It requires **zero account creation** and **no cloud sign-in**. All your portfolio data is stored privately on your phone's native SQLite database.

---

## 🖼️ App Preview & Interface

*(Add app screenshots or screen recording GIFs in the `media/` folder to highlight key UI screens)*

| Dashboard Overview | Stock Holdings | Mutual Funds | History & Analytics |
|:---:|:---:|:---:|:---:|
| ![Dashboard](media/screenshot_dashboard.png) | ![Stocks](media/screenshot_stocks.png) | ![Mutual Funds](media/screenshot_mf.png) | ![History](media/screenshot_history.png) |

---

## 🚀 Key Features & Highlights

### ⚡ Latest in Version 1.8.0
* **Direct SQL Year Stats & Aggregations**:
  * Added instant direct SQL calculation (`getAggregatedYearStats`) for Calendar Year (CY) & Financial Year (FY) totals across Dividends and One-Time Charges.
* **Lazy Sub-Tab Rendering & Cold-Start Optimization**:
  * Implemented lazy sub-tab mounting (`hasVisited*`) across all tab screens, deferring heavy queries and calculations until tabs are visited.
* **Mutual Fund Calculator & Entry Improvements**:
  * Added quick calculation action buttons ("Calc Units", "Calc Amount", "Est. Stamp Duty") in MF trade modals.
  * Added 1-tap "Redeem All" button to auto-fill units and estimate redemption proceeds.
  * Improved AMFI scheme search suggestions and fallback lookup handling.
* **Atomic Corporate Actions & FIFO Calculation Fixes**:
  * Replaced nested SQL calls with atomic transaction writes in Stock Splits, Reverse Splits, Demergers, and Mergers.
* **UI/UX Polishing & Virtualization**:
  * Refactored Dividends and MF Trades lists to single `FlatList` with `ListHeaderComponent`, eliminating nested scrolling friction.
  * Added synchronized horizontal header scrolling in Archived Trades and Archived Dividends tables.
  * Added `KeyboardAvoidingView`, tap-to-dismiss, and hardware back-button support across all modals.
  * Added strict date validation (`isValidDisplayDate`, `isFutureDate`) to parsed trade confirmations.

### 📊 Portfolio Engine & Capabilities
* **100% Privacy & Local Storage**: Powered by SQLite (`expo-sqlite`), keeping your financial data entirely on your device. Zero cloud uploads, zero external telemetry.
* **Corporate Actions Engine**: Comprehensive automated engine supporting:
  * **Stock Splits & Reverse Splits**: Adjusts holding quantities and cost basis per share seamlessly.
  * **Bonus Issues**: Allocates free bonus shares while maintaining original tax acquisition dates.
  * **Demergers**: Dual cost allocation between parent and spin-off entities based on cost ratio percentages.
  * **Mergers & Swaps**: Converts target stock positions to acquiring stock positions with swap ratios, preserving original trade history and cash dividends.
  * **Live Impact Preview**: Real-time modal calculation preview before executing any corporate action.
* **Benchmark Returns & USD-Adjusted Nifty**:
  * Multi-period performance card comparing **Portfolio XIRR** vs **Nifty 50** vs **USD-Adjusted Nifty** across 1y, 2y, 3y, 5y, 7y, and 10y trailing periods.
  * Local SQLite caching of historical index values and USD/INR exchange rates (`usd_inr_prices`).
* **Custom Grouping & Concentration Limits**:
  * **Market Cap & Sector Tagging**: Custom sector tagging and automatic/manual Market Cap classification (Large Cap, Mid Cap, Small Cap) with search and batch actions.
  * **Configurable Concentration Warnings**: Custom weight threshold rules with visual warning and danger badges when stock or mutual fund allocations exceed safety targets.
* **One-Time Portfolio Charges**:
  * Dedicated management for annual maintenance charges (AMC), dynamic portfolio fees, and one-time deductions with automatic cash balance integration and CSV sync.
* **Booked P&L 16-Criteria Sorting & Advanced Filtering**:
  * 16-criteria sorting modal (Sell/Buy Date, Net/Gross P&L %, Net/Gross P&L Amount, CAGR/XIRR, Symbol A-Z/Z-A).
  * Multi-criteria filters for Asset Type (`ALL`, `STOCK`, `MUTUAL_FUND`), Result Type (`ALL`, `PROFIT`, `LOSS`), and Holding Term (`ALL`, `ST`, `LT`).
* **On-Device PDF Contract Note Parser**: Instantly import historical trades from Zerodha contract notes. Features an interactive verification editor to manually verify, correct, or adjust parsed trade quantities, ISIN codes, charges, and STT before saving. Uses a sandboxed background WebView running PDF.js locally.
* **Advanced Mathematical Engines**:
  * **XIRR Engine Guard & Bisection Numerical Fallback**: Custom pure-JavaScript Newton-Raphson XIRR solver enhanced with Bisection numerical fallback for non-convergent or extreme cashflow sets.
  * **FIFO (First-In, First-Out)**: Automatic ledger matching of BUY and SELL transactions for precise realized/unrealized profit-and-loss calculation.
  * **CAGR (Compound Annual Growth Rate)**: Fallback computation for holdings with fewer than three distinct cash flows.
* **Automated Data Protection**: Silent weekly auto-backups to CSV files, keeping a rolling window of the last 5 backups in local storage with instant restore UI.
* **Sensitive Credentials Security**: Stores broker PDF passwords using device-level hardware encryption via Expo's `SecureStore` (Android Keystore / iOS Keychain).

---

## 🛠️ System Architecture

FinzTrack is architected to be self-sufficient, relying on native modules and modular helper engines for local calculations.

```mermaid
graph TD
    subgraph UI Layer
        UI["React Native UI / Expo Router Screens<br>(Dashboard, Stocks, Mutual Funds, History, Config & Logs)"]
    end

    subgraph State & Logic Layer
        Hooks["Custom Scoped State Hooks<br>(useDashboardState, useStocksState, useMFState, useHistoryState, useConfigLogsState)"]
        Calc["Financial Math Engines<br>(FIFO Queue, Newton-Raphson + Bisection XIRR, Corporate Action Math)"]
    end

    subgraph Storage & Security Layer
        DB["Local SQLite Database<br>(expo-sqlite / finztrack.db)"]
        SS["SecureStore<br>(Keychain / Keystore for Encrypted PDF Passwords)"]
        FS["expo-file-system<br>(Rolling Weekly Sandboxed CSV Backups)"]
    end

    subgraph External & Native Services
        API["Public Price APIs<br>(Public Yahoo Finance & AMFI NAV APIs - No PI Sent)"]
        WV["Sandboxed WebView Engine<br>(Local PDF.js Contract Note Parser)"]
    end

    %% Interactions
    UI <-->|State Bindings & Actions| Hooks
    Hooks <-->|Compute FIFO, XIRR & Corporate Actions| Calc
    Hooks <-->|Direct SQL Operations| DB
    Hooks <-->|Read/Write Encrypted Passwords| SS
    Hooks <-->|Export/Import Backups| FS
    Hooks --->|Sync Market Prices & Benchmarks| API
    Hooks <-->|Local PDF Parsing| WV
```

---

## 🗄️ Database Schema Design

FinzTrack uses local SQLite relational tables (`finztrack.db`) structured to guarantee transactional integrity.

```text
  ┌────────────────┐           ┌───────────────────┐
  │     stocks     │           │   mutual_funds    │
  ├────────────────┤           ├───────────────────┤
  │ id (PK)        │           │ id (PK)           │
  │ symbol         │           │ scheme_code (UQ)  │
  │ name           │           │ name              │
  │ current_price  │           │ current_nav       │
  │ isin           │           │ category          │
  │ sector         │           │ cap_type          │
  │ cap_type       │           └─────────┬─────────┘
  └───────┬────────┘                     │ 1
          │ 1                            │
          │                              │ 0..*
          │ 0..*                         │
  ┌───────▼────────┐           ┌─────────▼─────────┐
  │  stock_trades  │           │     mf_trades     │
  ├────────────────┤           ├───────────────────┤
  │ id (PK)        │           │ id (PK)           │
  │ stock_id (FK)  │           │ mf_id (FK)        │
  │ trade_date     │           │ trade_date        │
  │ quantity       │           │ quantity          │
  │ price          │           │ price             │
  │ type (BUY/SELL)│           │ type (BUY/SELL)   │
  │ dp_charges     │           │ entry_load        │
  │ stt_charges    │           │ stt_charges       │
  └────────────────┘           └───────────────────┘

  ┌─────────────────────────────────────────────────────────────────────────────────────────────┐
  │                                     CORPORATE & CHARGES                                     │
  ├─────────────────────────────────────────────────────────────────────────────────────────────┤
  │ corporate_actions: id (PK), action_type, target_stock_id, acquiring_stock_id, ratio_from,   │
  │                    ratio_to, action_date, notes                                             │
  │ one_time_charges:  id (PK), title, amount, charge_date, notes                               │
  │ usd_inr_prices:    date (PK), rate                                                          │
  └─────────────────────────────────────────────────────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────────────────────────────────────────────────────┐
  │                                     OTHERS & LOGS                                           │
  ├─────────────────────────────────────────────────────────────────────────────────────────────┤
  │ settings: key (PK), value                                                                   │
  │ dividends: id (PK), stock_id (FK), record_date, amount_per_share                            │
  │ booked_pnl: id (PK), asset_type, symbol, buy_date, sell_date, quantity, buy_price,          │
  │             sell_price, pnl_amount, holding_type (ST/LT)                                    │
  │ performance_logs: id (PK), snapshot_date, total_value, stocks_value, mfs_value, cash_value, │
  │                   daily_change, overall_xirr                                                │
  └─────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 📱 Performance Statistics & Resource Overhead

| Metric | Profile Value | Note / Explanation |
|---|---|---|
| **RAM Utilization** | ~80 - 120 MB | Low footprint. Hidden WebView for PDF.js consumes ~15MB strictly during parsing, and SQLite engine requires ~2MB. Safely runs on budget mobile devices. |
| **Storage Overhead** | ~5 - 10 MB | Database grows linearly (~1.5KB per trade log). Automatic backup system maintains a maximum of 5 rolling CSV copies (~200KB each). |
| **CPU Duty Cycle** | ~0.1% peak | Idle battery usage is zero. The XIRR engine performs rapid calculations (under 30ms for 200 trades). |
| **Data Privacy** | 100% On-Device | Fully sandboxed on Android & iOS. No user metrics or telemetry are transmitted. |

---

## 🔒 Privacy Policy & Data Control

FinzTrack is designed with a **privacy-first, local-only architecture**. 
- Read our full [**Privacy Policy**](PRIVACY_POLICY.md).
- Detailed version history is documented in the [**Changelog**](CHANGELOG.md).

---

## 📄 License
Proprietary and Confidential. All rights reserved.
