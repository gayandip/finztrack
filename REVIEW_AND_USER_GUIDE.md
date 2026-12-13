# FinzTrack v1.9.0 — Product Review & Complete User Manual 📱📊

---

## 🌟 Executive Product Overview

**FinzTrack** is a high-performance, local-first mobile portfolio manager built for **Android** and **iOS**. Unlike conventional financial apps that require cloud accounts, track browsing habits, or transmit portfolio data to remote servers, FinzTrack operates **100% offline and on-device**.

All calculations—from strict FIFO (First-In, First-Out) lot matching, corporate action cost-basis reallocations, and Financial Year STCG/LTCG tax breakdowns to daily cash reconstruction for bank interest estimation and Newton-Raphson/Bisection XIRR computations—run entirely inside your phone's native SQLite database engine (`finztrack.db`).

| Attribute | Specification |
|:---|:---|
| **App Version** | `1.9.0` (Android `versionCode: 5` · iOS `buildNumber: "2"`) |
| **Framework Stack** | Expo SDK 58 · React Native `0.88.2` · React `19.3.0` · TypeScript `6.0` · NativeWind v4 |
| **Operating System** | Android 10.0+ (API 29+) / iOS 15.0+ |
| **Supported Architecture** | `arm64-v8a` (64-bit native engine) |
| **Data Storage Model** | Sandboxed native SQLite (`finztrack.db` · `WAL` mode · 13 tables · 23 indexes) |
| **Telemetry & Analytics** | **Zero (0%)** — No tracking, no ads, no cloud telemetry |
| **Sensitive Data Encryption** | Android Keystore / iOS Keychain (`expo-secure-store`) |
| **Market Data Sources** | Public Yahoo Finance (`^NSEI`, `USDINR=X`, NSE/BSE Stocks) & `MFAPI.in` (AMFI NAVs) |

---

## 🖼️ App Interface Preview (v1.9.0 Demo Data)

| Dashboard Overview | Stock Holdings | Mutual Funds | History & Tax Summary | Logs & Config |
|:---:|:---:|:---:|:---:|:---:|
| <img src="media/screenshot_dashboard.jpg" width="155" alt="Dashboard" /> | <img src="media/screenshot_stocks.jpg" width="155" alt="Stocks" /> | <img src="media/screenshot_mf.jpg" width="155" alt="Mutual Funds" /> | <img src="media/screenshot_history.jpg" width="155" alt="History" /> | <img src="media/screenshot_config.jpg" width="155" alt="Config" /> |

---

## 🔒 Security & Privacy Review: Is It Safe to Publish & Use?

### 1. Can Anyone Hack or Exploit the APK?
* **Zero Cloud Credentials in Code**: FinzTrack has no backend servers, Firebase keys, Supabase tokens, or third-party cloud APIs. Everything runs locally on your device.
* **Production Code Obfuscation (Proguard/R8)**: Android release builds enable `enableProguardInReleaseBuilds: true` to minify and obfuscate native/Java bytecode.
* **Production Console Stripping**: Release builds use `babel-plugin-transform-remove-console` (preserving only `error` boundaries) so runtime variables, trade values, and debug output are not emitted to device logs.
* **OS-Level Sandboxing**: All SQLite databases and rolling CSV auto-backups reside in the app's private sandboxed internal directory (`/data/data/com.finztrack/` on Android, app Documents sandbox on iOS).
* **Hardware-Backed Password Encryption**: Saved contract note PDF passwords are stored via `expo-secure-store` (Android Keystore / iOS Keychain) and are never written in plain text to SQLite or exported CSV backups.

### 2. What About Network Permissions?
FinzTrack only declares the standard `INTERNET` permission. Network calls are triggered strictly when you tap **Sync Prices**, **Sync Nifty**, **Lookup NAV**, or **Sync** in Returns Comparison, sending only public stock tickers or AMFI scheme codes—never personal identifiers, quantities, or portfolio values.

### 3. Stability & Data Integrity Guards (Upgraded in v1.9)
* **Deferred Post-Paint Startup**: `initDb(true)` initializes SQLite right after the first frame paints (`_layout.tsx`), avoiding cold-start ANRs on entry-level Android devices, with background cache/orphan cleanup deferred by 1.5 seconds.
* **Safe Android Exit & WAL Checkpoint**: Pressing Back at the root Dashboard tab opens `ConfirmExitModal` to prevent accidental exits and calls `flushDbBeforeExit()` so SQLite WAL writes are cleanly flushed.
* **Snapshot Date Locking**: Trades, dividends, archived dividends, and Other G/L entries dated on or before your latest **Performance Snapshot** are automatically locked (`🔒`) to preserve historical XIRR integrity.

---

## 🚀 Key Capabilities: What Can FinzTrack Do?

### 1. 📊 Dashboard: Overview, Performance & Deep Analytics
* **Overview Sub-Tab**: Displays **Total Net Worth**, **Total P&L**, **Total XIRR** (including cash), **Combined (S+M) XIRR** (excluding cash), **Total All-time Gains**, **Total Money** (Invested + Cash), **Assets Breakdown** (Stocks, Mutual Funds, inline-editable **Cash Balance**), and **Financial Ledgers** (Lifetime Realized Profits, Active Dividends, Lifetime Dividends, Active Trade Charges, and Other Gains/Losses).
* **Performance Sub-Tab**: Tracks **1y, 2y, 3y, 5y, 7y, and 10y** trailing portfolio XIRR cards, a **Recalculate** action, and a synchronized horizontal snapshot ledger showing Invested, Current, Cash, Total Money, Net Worth, Nifty Equivalent Value, Net Amount Added, and interval breakdowns (`P / D / C / O` — Profit, Dividend, Charges, Others).
* **Analytics Sub-Tab (Enhanced in v1.9)**:
  * **Portfolio Asset Allocation**: Dual stacked allocation bars comparing **Current Value** vs **Invested Capital** across Stocks, Mutual Funds, and Cash (rounded cleanly to 100%).
  * **Returns Comparison**: Compares **Nifty 50**, **Nifty (USD)**, **Total XIRR**, and **XIRR (USD)** across trailing multi-year periods using incrementally cached Yahoo Finance history.
  * **TrendLineChart & TrailingYearsBarChart**: Interactive net-worth/invested trend line and Calendar Year (CY) vs Financial Year (FY) grouped performance bars.
  * **Portfolio Performance Stats**: Average & Median Booked P&L, **Max Profit & Max Loss**, **Reward/Risk Ratio** (`Avg Profit ÷ Avg Loss`), **Edge / Profit Factor** (`Total Profits ÷ Total Losses`), and a **4-tier Win Rate** grid (`Win >=0%`, `Good >=10%`, `Big >=15%`, `Big+ >=20%`) across Closed Trades, Active Stocks, and Mutual Funds.

### 2. 📈 Stock Portfolio, Grouping & Corporate Actions
* **Holdings, Active Trades & Dividends**: Track real-time unrealized P&L, weightage concentration badges (configurable `green`/`yellow`/`orange`/`red` thresholds), FIFO lot holding periods, Nifty Alpha per trade, and CY/FY dividend stats.
* **Batch Price Editor & Live Sync**: Tap **Edit Prices** to update all stock LTPs (and toggle to MF NAVs) in one searchable modal (`UpdateHoldingsPricesModal`), or tap **Sync Prices** for Yahoo Finance NSE/BSE updates.
* **Market Cap & Custom Sector Grouping**: Use **Manage Groups** to batch-tag stocks into **Large Cap**, **Mid Cap**, **Small Cap**, or custom **Sectors** with allocation % and P&L per group.
* **Search, Sort & Term Filters (v1.9)**: Dedicated **Search** and **Sort** modals across Holdings, Active Trades, and Dividends, plus `All` / `ST` / `LT` holding-term filters.
* **Atomic Corporate Actions (`Active Trades > Corp Action`)**: Supports **Stock Split**, **Reverse Split**, **Bonus Issue**, **Demerger** (parent + spin-off cost split), and **Merger / Swap**, complete with a **Live Impact Preview** before executing atomically.

### 3. 📄 On-Device PDF Contract Note Parser
* Parses ISIN-format broker contract note PDFs (such as Zerodha) locally via a hidden `PDF.js` WebView—your files never leave the device.
* Extracts Trade Date, ISIN, Symbol, Buy/Sell Quantity, Price, Brokerage/Exchange Charges, and STT, then opens `ConfirmParsedTradesModal` so you can review, edit, validate dates, or remove rows before committing to FIFO.

### 4. 💼 Mutual Funds & Smart Calculators
* **Live AMFI Lookup**: Search schemes by name or enter an AMFI scheme code and tap **Lookup NAV** (`MFAPI.in`).
* **Smart Trade Form (`Add Transaction` / `Edit`)**:
  * **⚡ Calc** buttons next to **NAV**, **Units**, and **Entry Charges / Stamp Duty** (`mf_entry_load`) so each field stays editable without typing lag.
  * **Redeem All** shortcut on `SELL` trades to auto-fill 100% of available units and estimate redemption proceeds.
  * Batch **Edit NAVs** and `All` / `ST` / `LT` + Search/Sort controls.

### 5. 🏆 History, Booked P&L & FY Tax Summary (New in v1.9)
* **Booked P&L**: 16-criteria **Sort** modal, **Search**, CY/FY date pills, Asset Type (`All`, `Stocks`, `MF`), and Result (`All`, `Gain`, `Loss`) filters, plus manual P&L entry and 90-day post-sell **Archived Dividend** logging on locked trades.
* **FY Tax & Gains Summary (`Calc Tax`)**:
  * Switch between Financial Years (`FY25`, `FY26`, `FY27`, etc.).
  * Separate **Short-Term** (`Held < ltcg_days_threshold`) and **Long-Term** (`Held >= ltcg_days_threshold`) cards showing Gross, Profit, Loss, Charges, Excl. STT (claimable charges), and Net.
  * **Quarter-Wise Breakdown (Q1–Q4)** table with ST/LT Gross, Dividends, and ST/LT/Total Charges.
  * **1-Tap CSV Export**: Exports `Finztrack_Tax_FYxx.csv` containing Quarter Summary, Realized Trades, and FY Dividends.
* **Archive Trades & Archive Dividends**: Full historical audit trail with synchronized horizontal scrolling, search, and date sorting.

### 6. 🧾 Logs & Config: Other Gains/Losses, Interest Estimator & Backups (New in v1.9)
* **Unified Other G/L Ledger**: Log **Charge** (`-`), **Interest** (`+`), **Tax** (`-`), and **Other** (`+/-`) entries with type filter pills, CY/FY stats, and snapshot lock safety.
* **Bank Interest Estimator**: Accessible from the `Log G/L` modal whenever **Interest** is selected. Reconstructs your daily cash balance between any two dates using `performance_logs` and cash-impacting events, calculates estimated interest at your chosen annual rate, and fills the entry form in one tap.
* **Configuration Ledger**: Edit `pdf_password` (masked, stored securely), `dp_charges`, `mf_entry_load`, `current_nifty_price`, and `ltcg_days_threshold` (default `365`).
* **Rolling Auto-Backups & Demo Mode**:
  * Automatically saves weekly silent CSV backups when data changes (up to **10** snapshots retained).
  * **Restore from Auto-Backup** modal lets you inspect snapshots, restore in one tap, export a snapshot folder, or load **Demo Dummy Data** (11-table sample portfolio) safely—with an option to back up your live portfolio first.

---

## 📖 Step-by-Step User Guide: How to Use FinzTrack

### Step 1: Installing or Upgrading to v1.9.0
1. **Back Up First (If Upgrading from v1.8.0)**: Open **Log & Config > App Configs** and tap **Export CSVs** (or create a manual snapshot in **Restore from Auto-Backup**) before updating.
2. Download the `finztrack-v1.9.0.apk` from GitHub Releases and install it over your existing `com.finztrack` app (if prompted for *"Install unknown apps"*, allow it for your browser/file manager).
3. On first launch, v1.9.0 automatically runs SQLite V4/V5 migrations (converting legacy One-Time Charges into `other_gains_losses` and initializing `ltcg_days_threshold = 365`) while preserving all existing trades, dividends, and snapshots.

### Step 2: Initial Setup & Constants
1. Open the **Log & Config** tab (far-right tab, or swipe left across tabs) and switch to **App Configs**.
2. Review **Configuration Ledger** values:
   * **Depository (DP) Charges (with 18% GST)** (default `15.34`)
   * **Mutual Fund Entry Load Charges (%)** (default `0.005`)
   * **Long-Term Holding Period (Days)** (default `365`)
   * **Zerodha Contract Note PDF Password** (optional—encrypted via Keystore/Keychain)
3. Go to **Dashboard > Overview** and tap the edit icon next to **Cash Balance** to set your starting trading/bank cash balance.

### Step 3: Recording Stock Trades (Manual or PDF Import)
* **Manual Entry**: Go to **Stocks**, tap **Manual**, select **BUY** or **SELL**, enter Symbol, Date (`DD-MM-YYYY`), Quantity, Price, Charges, STT, and optional Nifty Price, then tap **Save**.
* **Contract Note PDF Import**: On **Stocks**, tap **Import PDF**, pick your contract note PDF, verify/edit any parsed trades, STT, or charges in the confirmation modal, and tap **Confirm & Save**.

### Step 4: Recording Mutual Fund Transactions
1. Go to **Mutual Funds** and tap **Add Transaction**.
2. Choose **BUY (SIP/Purchase)** or **SELL (Redeem)**, type the scheme name or AMFI code, and tap **Lookup NAV** if needed.
3. Fill any two of **NAV**, **Invested/Redeemed Amount**, and **Units**, then tap **⚡ Calc** on the third field (and **⚡ Calc** on Entry Charges for 0.005% stamp duty, or **Redeem All** when exiting a fund).
4. Tap **Save Transaction**.

### Step 5: Updating Prices & Executing Corporate Actions
* **Sync or Edit Prices**: Tap **Sync Prices** on **Dashboard**, **Stocks**, or **Mutual Funds** for online quotes, or tap **Edit Prices** / **Edit NAVs** to update multiple holdings offline in one screen.
* **Corporate Actions**: Go to **Stocks > Active Trades**, tap **Corp Action**, choose Split / Reverse Split / Bonus / Demerger / Merger, check the **Live Impact Preview**, and confirm.

### Step 6: Generating Your Financial Year Tax Summary
1. Go to **History > Booked P&L**.
2. Tap **Calc Tax** in the controls bar.
3. Select your target Financial Year (`FY25`, `FY26`, `FY27`, etc.) at the top to review STCG, LTCG, Dividends, Quarter-Wise totals, and claimable charges (Excl. STT).
4. Tap **CSV** in the modal header to export `Finztrack_Tax_FYxx.csv` to your device.

### Step 7: Logging Bank Interest, Taxes & Charges
1. Go to **Log & Config > Other G/L** and tap **Log G/L**.
2. Choose **Charge**, **Interest**, **Tax**, or **Other**.
3. If logging **Interest**, tap **Calculate Estimated Bank Interest**, enter your annual savings rate (e.g., `2.5%`) and date range, tap **Recalculate Estimate**, and tap **Log This Interest** to auto-fill and save.

### Step 8: Exploring Safely with Demo Mode & Backups
1. Go to **Log & Config > App Configs > Restore from Auto-Backup**.
2. Review your local rolling snapshots (up to 10 retained) or tap **Load Demo** on the **Demo Dummy Data** card.
3. Choose **Backup & Load Demo** so a snapshot of your real portfolio is saved first—you can restore your real snapshot anytime from the same modal.

---

## ❓ Frequently Asked Questions (FAQ)

#### Q: Where is my data saved?
**A:** Exclusively inside your phone's native sandboxed SQLite database (`finztrack.db`) and private app backup folder (`backups/`). Nothing is stored in the cloud.

#### Q: What happens to my v1.8.0 data when I upgrade to v1.9.0?
**A:** Installing the v1.9.0 APK over v1.8.0 (`com.finztrack`) keeps your SQLite database intact and automatically migrates legacy One-Time Charges into the new **Other G/L** ledger (`other_gains_losses`). As a precaution, always run **Export CSVs** before upgrading.

#### Q: Why does XIRR show the same figure as Absolute Return for holdings under 1 year?
**A:** FinzTrack v1.9 enforces the standard **1-Year XIRR Guard**: for cash flows spanning `<= 365` days, annualizing short holding periods produces misleading exponential spikes, so the app returns exact Absolute Return % instead.

#### Q: Why does Android show "Play Protect: Unrecognized App" during APK install?
**A:** Sideloaded APKs downloaded directly from GitHub Releases are not distributed through Google Play Store, so Android displays a standard verification prompt. Verify the release source and tap *"More details"* > *"Install anyway"*.

#### Q: Does FinzTrack require a subscription or paid plan?
**A:** No. FinzTrack is 100% self-contained with zero subscriptions, ads, or feature paywalls.

---

*FinzTrack v1.9.0 — Precision Financial Tracking with Uncompromised Privacy.*
