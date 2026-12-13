# Changelog

All notable changes to the Finztrack app will be documented in this file.

## [1.9.0] - Stable (v1.9) - December 2026
- **Expo SDK 58 & Core Stack Upgrade**:
  - Upgraded to Expo SDK 58 (`react-native 0.88.2`, `react 19.3.0`, `typescript 6.0`, `react-native-reanimated 4.7`) with `reactCompiler` enabled.
- **Tax Summary & Financial Year Reporting**:
  - Added `TaxSummaryModal` on the History / Booked P&L tab with Financial Year (FY) selector, STCG/LTCG breakdowns (gross, profit, loss, charges, claimable charges), and CSV export.
  - Added configurable `ltcg_days_threshold` setting in `EditConstantModal` for long-term capital gains classification.
- **Other Gains, Losses & Bank Interest Estimator**:
  - Replaced legacy One-Time Charges (`OneTimeChargesTab`, `AddEditOneTimeChargeModal`) with a unified `OtherGainsLossesTab` and `AddEditOtherGainLossModal` supporting `INTEREST`, `TAX`, `CHARGE`, and `OTHER` entry types with type/date filters and SQL summaries.
  - Added `InterestEstimatorModal` and `interestEstimator.ts` to estimate bank interest across custom date ranges and rates with one-tap amount auto-fill.
- **Search, Sort & Navigation UX**:
  - Added reusable `SearchModal`, `SearchIconButton`, `SortIconButton`, and `SortToggleButton` components across list and holdings screens.
  - Added horizontal tab swipe navigation and `ConfirmExitModal` on Android root back press (`flushDbBeforeExit`) to prevent accidental app exits.
- **Built-In Demo Dataset & Storage Updates**:
  - Added `demoData.ts` (`DEMO_BACKUP_ID`) with a realistic 11-table sample portfolio dataset for safe showcases and testing, and increased rolling auto-backups to 10 snapshots.
  - Updated `db.ts` and `csvBackup.ts` with `WAL` mode, deferred post-paint startup init, and `other_gains_losses` schema, migrations, and backup/restore compatibility.
- **Dashboard, Calculations & Release Prep**:
  - Added 1-Year XIRR Guard (`<= 365` days returns exact Absolute Return %), Reward/Risk & Edge stats, 4-tier Win Rates, and refined `OverviewTab`, `AnalyticsTab`, `PerformanceTab`, `BenchmarkComparisonCard`, and `summary.ts`.
  - Bumped app version to `1.9.0` (`versionCode: 5`, `buildNumber: "2"`).

## [1.8.0] - Stable (v1.8) - September 2026
- **Direct SQL Year Stats & DB Indexes**:
  - Added direct SQL aggregation (`getAggregatedYearStats`) for Calendar Year (CY) & Financial Year (FY) totals across Dividends and Charges.
- **Lazy Sub-Tab Rendering & Cold-Start Optimization**:
  - Implemented lazy sub-tab mounting (`hasVisited*`) across all tab screens, deferring SQL queries and calculations until tabs are visited.
- **Mutual Fund Calculator & Entry Improvements**:
  - Added dedicated calculation action buttons ("Calc Units", "Calc Amount", "Est. Stamp Duty") in MF trade modals.
  - Added "Redeem All" button to auto-fill units and estimate redemption proceeds.
  - Improved AMFI scheme search suggestions and fallback lookup handling.
- **Corporate Actions & FIFO Calculation Fixes**:
  - Replaced nested SQL calls with atomic transaction writes in Stock Splits, Reverse Splits, Demergers, and Mergers.
- **UI/UX Polishing & Virtualization**:
  - Refactored Dividends and MF Trades lists to single `FlatList` with `ListHeaderComponent`, removing nested scrolling issues.
  - Added synchronized horizontal header scrolling in Archived Trades and Archived Dividends tables.
  - Added `KeyboardAvoidingView`, tap-to-dismiss, and hardware back-button support across all modals.
  - Added date validation (`isValidDisplayDate`, `isFutureDate`) to parsed trade confirmation.
  - Cleaned CSV export headers and updated app icons and splash assets.

## [1.7.0] - Stable (v1.7) - August 2026
- **Inline Price & NAV Quick Update Engine**:
  - Added multi-item batch price update modal (`UpdateHoldingsPricesModal`) on Stocks and Mutual Funds tabs for quick inline editing of current stock prices and MF NAVs in a single step.
- **Local Auto-Backups & Sandboxed Snapshot Management**:
  - Added interactive Auto-Backup manager (`AutoBackupRestoreModal`) with snapshot inspection, sandbox export, and one-click database restoration from rolling local backups.
- **Direct SQL Engine Architecture & UI Virtualization**:
  - Migrated list screens (Stock Trades, Dividends, MF Trades, Booked P&L, Archived Trades, Archived Dividends, Performance Logs, One-Time Charges) to direct SQL pagination, filtering, and summary calculations.
  - Implemented persistent tab view mounting (`display: flex/none`) to preserve scroll states and eliminate tab switching latency.
- **Granular Scoped DB Event & Caching System**:
  - Introduced domain-scoped database change listeners (`DbScope`) and targeted cache invalidation (`all`, `stocks`, `mf`, `history`, `dashboard`, `config`) to eliminate redundant re-renders.
- **Incremental Yahoo Finance Benchmark Sync**:
  - Upgraded Yahoo Finance benchmark history fetch (`^NSEI`, `USDINR=X`) with incremental range caching and bulk SQL insertion, eliminating N+1 network calls.
- **XIRR Engine Guard & Bisection Numerical Fallback**:
  - Enhanced XIRR calculation engine with Bisection numerical fallback for Newton-Raphson non-convergence on irregular or extreme cash flows.
- **Nifty Benchmark Entry & UI Refinements**:
  - Added optional Nifty price input fields to manual trade entry and edit forms for Stocks and Mutual Funds.
  - Added dividend sorting by amount (High to Low / Low to High).
  - Optimized calendar year and financial year portfolio aggregation logic.
  - Streamlined holdings interface by removing legacy manual weightage threshold modals and removed the logs and memories.

## [1.6.0] - Stable (v1.6) - August 2026
- **Corporate Actions Engine**:
  - Added support for Stock Splits, Reverse Splits, Bonus Issues, Demergers (dual cost allocation), and Mergers/Swaps preserving tax dates and charges.
  - Added real-time live impact preview modal before executing corporate actions.
- **Benchmark Returns & USD-Adjusted Nifty**:
  - Added Benchmark Comparison Card (Nifty 50 vs USD-Adjusted Nifty vs Portfolio XIRR across trailing 1y to 10y periods).
  - Added historical benchmark sync with local SQLite caching (`usd_inr_prices`).
- **Custom Holdings Grouping & Weight Threshold Config**:
  - Added batch group management for Market Cap categories (Large, Mid, Small Cap) and custom Sector tagging with search.
  - Added configurable weight threshold limits with visual warning/danger concentration badges on Stock and MF holdings.
- **Holding Term Filters (ST vs LT)**:
  - Added `All`, `ST` (Short-Term), and `LT` (Long-Term) quick filter segment controls to Stock Trades and MF Trades.
- **Booked P&L Sorting & Advanced Filtering**:
  - Added sorting modal supporting 16 criteria (Sell/Buy Date, Net/Gross P&L %, Net/Gross P&L, CAGR/XIRR, Symbol A-Z/Z-A).
  - Added multi-criteria filters for Asset Type (`ALL`, `STOCK`, `MUTUAL_FUND`) and Result Type (`ALL`, `PROFIT`, `LOSS`).
- **90-Day Lock Rule for Closed Trade Dividends**:
  - Enforced 90-day window restriction for logging ex-dividends on closed trades under locked snapshots.
- **One-Time Portfolio Charges**:
  - Added dedicated one-time charges management (AMC, dynamic fees) with cash deduction, date-locking, and CSV sync.
- **Nifty Benchmark & Outperformance Fixes**:
  - Combined Stock and Mutual Fund Nifty benchmark values to fix overall portfolio outperformance (Alpha).
  - Fixed Nifty return percentage calculation across holdings and trade tables relative to Nifty value.
- **Contract Note Parser & ISIN Extraction**:
  - Added ISIN code extraction in PDF contract note parser and improved symbol matching for broker notes.
  - Dynamic total fee allocation math by evaluating obligation totals versus listed fee line items.
- **Database Reliability & Auto-Cleanup**:
  - Automatic master entry cleanup removing empty stock/mutual fund records when active trades are cleared/sold out.
  - Added initial mount guards (`isInitialMountRef`) across all tab screens to eliminate duplicate data refetches.
  - Extended CSV backup and restore schemas to sync `corporate_actions`, `one_time_charges`, and cached `usd_inr_prices`.
- **UI & Financial Metrics Polish**:
  - Added Unrealized Net P&L label and gross investment percentage to MF Trades top card.
  - Corrected MF holdings net P&L display before sell charges.
  - Fixed pre-filled values in performance log modal when changing dates.
  - Updated Stock Archived Trades top card to display total invested amount including charges.
  - Added future date validation (`isFutureDate`) to prevent invalid future snapshot logs.
  - Added detailed asset breakdown (Stocks, Mutual Funds, Cash balance) with color legends in Analytics overview card.

## [1.5.0] - Stable (v1.5) - June 2026
- **Tab Architecture & Modular Refactor**:
  - Created unified **History Tab** consolidating Booked P&L, Archived Trades, and Archived Dividends.
  - Reorganized Settings & Memories into the **Config & Logs Tab** for managing portfolio constants, price checkpoints, snapshots, and logs.
- **Ex-Dividends & Locking**:
  - Added ex-dividends logging for sold positions, and locked transactions before the checkpoint date.
- **Unified Portfolio Analytics**:
  - Renamed subtab to Analytics; added average/median booked profit and 3-tier win rates (Win, Big, Big+) across asset types.
- **Dynamic XIRR Cards**:
  - Added 1y, 2y, 3y, 5y, 7y, and 10y trailing performance cards at the top of the Performance tab.
- **Historical Annual Review**:
  - Added a trailing 3-5 year grouped bar chart (CY vs FY) for P&L, Dividends, and Charges using HTML5 Canvas.
- **Scanned PDF Trade Editor**:
  - Added real-time edit/delete controls in parsed trade details before saving with total recalculations.
- **Tax Readiness & DP Cap**:
  - Added separate STT tracking in database, PDF parser, and CSV backups/restores.
  - Supported display and manual editing of STT per trade in the parsed trades validation modal.
  - Implemented same-day intraday DP charges exemption and single daily DP charges limit rule.
- **UX & Database Reliability**:
  - Added keyboard-avoiding views to modals and optimized splash icons.
  - Wrapped all stock and mutual fund sell operations in database transactions for crash-safe atomic writes.

## [1.4.0] - Stable (v1.4) - June 2026
- **Aesthetic & Icons Fixes**:
  - Added Android adaptive icon (`adaptive-icon.png`) to support newer Android shapes (Android 8+).
  - Modified and optimized `splash-icon.png` (removed solid background, scaled/centered logo within safe zone to prevent Android 12+ circular clipping/cut-off issue).
  - Optimized size of `icon.png` and `splash-icon.png` to keep the app lightweight.
- **Project & Build Config**:
  - Cleaned up dependencies in `package.json` and `.gitignore` configurations.
  - Added build properties config in `app.json` for Android SDK 29+ compatibility and Proguard optimizations.

## [1.3.0] - Stable (v1.3) - June 2026
- **Database & Sync**:
  - Enhanced weekly automatic backup process and silent background backup validation.
  - Added validation safeguards during CSV import/export to block duplicate trade imports and prevent header parsing errors.
- **Calculations & Data**:
  - Added `calculations.ts` utility file for modular financial calculations.
  - Refactored API and DB interaction utility files.

## [1.2.0] - Beta Release (v1.2) - June 2026
- **Interactive Portfolio Visualizations**:
  - Introduced `TrendLineChart` component for dynamic portfolio valuation and growth tracking over time.
- **Robustness & Stability**:
  - Added custom `ErrorBoundary` component to handle runtime errors gracefully.
- **UI & Flow Improvements**:
  - Substantial refactoring of Settings and Memories screens.
  - Improved hooks for dashboard, stocks, and memories state.
- **EAS Build & Policies**:
  - Configured EAS Build (`eas.json`).
  - Added Privacy Policy and comprehensive README.

## [1.1.0] - Initial Beta - June 2026
- **Core Portfolio Enhancements**:
  - Enhanced multi-asset tracking for Stocks and Mutual Funds with tax & cost-basis allocation refinements.
- **Contract Note PDF Parser Polish**:
  - Improved broker symbol matching and fee line-item parsing for Zerodha, Angel One, and Groww contract notes.

## [1.0.0] - Foundational Release - June 2026
- **Base Architecture & Foundation**:
  - Established complete system architecture, core application state pipelines, local SQLite database schemas, and tab navigation framework serving as the base for all portfolio operations.
- **Multi-Asset Portfolio Engine**:
  - Initialized Stocks and Mutual Funds tracking with FIFO cost-basis and tax accounting logic.
- **Contract Note PDF Parser**:
  - Automated extraction of trades, prices, stamp duty, STT, and brokerage charges from Zerodha, Angel One, and Groww PDF contract notes.
- **Dividend & Performance Logs**:
  - Integrated dividend tracking (cash payout and ex-date logging), snapshot logs, and portfolio XIRR calculation engine.
- **Local-First Privacy Architecture**:
  - Fully offline local-first SQLite storage architecture ensuring complete data privacy and security on-device.
