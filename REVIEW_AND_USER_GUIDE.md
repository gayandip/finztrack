# FinzTrack v1.8.0 — Product Review & Complete User Manual 📱📊

---

## 🌟 Executive Product Overview

**FinzTrack** is a high-performance, local-first mobile portfolio manager built for Android and iOS. Unlike conventional financial apps that require cloud accounts, track personal browsing habits, or transmit portfolio data to remote servers, FinzTrack operates **100% offline and on-device**.

All calculations—from strict FIFO (First-In, First-Out) transaction matching and corporate action cost basis reallocations to complex multi-cashflow Newton-Raphson XIRR computations—run entirely in your phone's native SQLite database engine.

| Attribute | Specification |
|:---|:---|
| **App Version** | `1.8.0` (Build VersionCode: `4`) |
| **Operating System** | Android 10.0+ (API 29+) / iOS 15.0+ |
| **Supported Architecture** | `arm64-v8a` (Optimized 64-bit native engine) |
| **Data Storage Model** | Sandboxed native SQLite (`finztrack.db`) |
| **Telemetry & Analytics** | **Zero (0%)** — No tracking, no ads, no cloud telemetry |
| **Sensitive Data Encryption** | Android Keystore / iOS Keychain (`expo-secure-store`) |
| **Market Data Sources** | Public Yahoo Finance (`^NSEI`, `USDINR=X`, Stocks) & AMFI NAV APIs |

---

## 🔒 Security & Privacy Review: Is it Safe to Publish & Use?

### 1. Can Anyone Hack or Exploit the APK?
* **Zero Cloud Credentials in Code**: FinzTrack does not use any cloud database (no Firebase secret keys, Supabase service roles, AWS credentials, or custom backend API tokens). Everything is computed on the user's handset. Reverse-engineering the APK exposes no server keys because none exist.
* **Production Code Obfuscation (Proguard/R8)**: Release builds are compiled with `enableProguardInReleaseBuilds: true`. Java/Kotlin bytecodes are minified and obfuscated.
* **Zero Production Console Logs**: The release pipeline incorporates `babel-plugin-transform-remove-console` to eliminate runtime logging of variables, trade values, or database transactions.
* **Native Sandboxing**: All trade records, notes, and database snapshots are housed within Android's private internal storage directory (`/data/data/com.finztrack/`). Other applications on the device cannot access FinzTrack's database without root permissions.
* **Hardware-Backed Password Encryption**: If you save your broker's contract note PDF password, it is encrypted via AES-256 GCM inside the device's hardware Keystore / Keychain. It is never stored in plain text or written into SQLite tables.

### 2. What About Network Permissions?
FinzTrack only requests standard `INTERNET` access. This is strictly utilized to fetch public stock market prices from Yahoo Finance and daily NAV figures from AMFI India. **No personal data, holding quantities, or device identifiers are ever transmitted.**

---

## 🚀 Key Capabilities: What Can the App Do?

### 1. 📈 Comprehensive Stock Portfolio Management
* **Real-Time Holdings & P&L**: Track invested amounts, current market value, daily gain/loss, and total unrealized returns.
* **FIFO Realized Gain Matching**: Every SELL trade automatically pairs with earlier BUY lots on a First-In, First-Out basis to calculate accurate capital gains and holding periods.
* **Batch Price Updates**: Quickly update current prices across all holdings in seconds via the `UpdateHoldingsPricesModal`.
* **Sector & Market Cap Tagging**: Assign custom sectors and market-cap tiers (Large Cap, Mid Cap, Small Cap) to visualize allocation concentration.

### 2. 💼 Mutual Funds Portfolio & Smart Calculator (Enhanced in v1.8)
* **Live AMFI Search**: Auto-search and select from thousands of active Indian mutual fund schemes with official AMFI codes and daily NAV updates.
* **Smart SIP & Trade Modals**:
  * **Calc Units**: Enter your investment amount and NAV to auto-compute fractional units.
  * **Calc Amount**: Enter units and NAV to compute gross investment value.
  * **Est. Stamp Duty**: Calculates regulatory stamp duty charges (0.005%) automatically.
  * **Redeem All**: Auto-populates total available units and estimates net redemption proceeds in a single tap.

### 3. ⚖️ Corporate Actions Suite (Atomic Transactions)
Corporate actions can distort portfolio returns if not handled correctly. FinzTrack includes a dedicated Corporate Actions engine:
* **Stock Splits & Reverse Splits**: Adjusts holding quantities and historical cost basis per share while keeping invested capital intact.
* **Bonus Issues**: Allocates free bonus shares with an acquisition price of zero, preserving original tax acquisition dates.
* **Demergers / Spin-offs**: Splits original cost basis between the parent entity and new spin-off entity according to the official regulatory cost ratio.
* **Mergers & Swaps**: Converts shares of target company to acquiring company based on swap ratios, safely transferring trade history and cash dividends.
* **Live Impact Preview**: Preview the before-and-after breakdown before confirming any action.

### 4. 📄 On-Device Zerodha PDF Contract Note Parser
* Import contract notes directly from Zerodha without third-party converters.
* Uses an isolated on-device PDF.js WebView to extract stock trades, exchange order IDs, brokerage, STT, exchange transaction fees, and ISIN codes.
* **Interactive Verification Editor**: Review and adjust parsed quantities, prices, or charges in an interactive modal before committing them to the permanent ledger.

### 5. 📊 Trailing Benchmark Performance & USD-Adjusted Alpha
* Compares your personal **Portfolio XIRR** against benchmark indices across trailing periods: **1 Year, 2 Years, 3 Years, 5 Years, 7 Years, and 10 Years**.
* **Nifty 50 Benchmark**: Syncs historical `^NSEI` closing levels.
* **USD-Adjusted Nifty 50**: Factors in rupee depreciation (`USDINR=X`) to evaluate performance in real global currency terms.
* **Alpha Indicator**: Instantly view whether your stock picking is outperforming or underperforming the index.

### 6. 🏆 History, Booked P&L & Tax Analytics
* **16-Criteria Sorting Modal**: Sort realized trades by Sell Date, Buy Date, Net P&L (₹), Net P&L (%), Gross P&L, Holding Period, CAGR, XIRR, or Symbol A-Z.
* **Holding Term Separation**: Filter between Short-Term (ST) and Long-Term (LT) capital gains for tax preparation.
* **Win-Rate Breakdown**: Deep analytics displaying Win Rate (%), Big Win Rate (>= 20%), and Super Win Rate (>= 50%).
* **Aggregated Year Stats (New in v1.8)**: Instant direct SQL aggregation of Calendar Year (CY) and Financial Year (FY) totals for dividends and one-time charges.

### 7. 🛡️ Rolling Auto-Backups & One-Click Sandbox Restore
* Automatically maintains up to 5 rolling historical snapshots in device storage.
* Inspect snapshot table counts, file sizes, and timestamps before restoring.
* Export full portfolio data as clean CSV files anytime for spreadsheets or external archiving.

---

## 📖 Step-by-Step User Guide: How to Use FinzTrack

### Step 1: Downloading and Installing the APK
1. Download the `finztrack-v1.8.0.apk` asset from the public GitHub Releases page.
2. Open the downloaded file on your Android device.
3. If prompted by Android security (*"Install unknown apps"*), grant permission for your browser or file manager to install APKs.
4. Tap **Install** and launch **FinzTrack**.

### Step 2: First Launch & Configuration
1. Open the **Config & Logs** tab (gear icon on the navigation bar).
2. Set your **Cash Balance Checkpoint** (your initial cash holding in your trading account).
3. (Optional) Save your Zerodha PDF password in Secure Settings so imported contract notes unlock automatically.

### Step 3: Recording Your First Stock Trade
1. Navigate to the **Stocks** tab and tap the **+ Trade** button.
2. Enter the stock symbol (e.g., `TCS`, `INFY`, `RELIANCE`).
3. Select **BUY** or **SELL**, enter Trade Date, Quantity, and Execution Price.
4. Add any brokerage or DP charges if applicable.
5. Tap **Save Trade**. The app immediately recalculates your average cost basis, total invested amount, and portfolio weight.

### Step 4: Importing via Zerodha PDF Contract Note
1. On the **Stocks** tab, tap **Import Contract Note (PDF)**.
2. Select your downloaded Zerodha trade PDF from your phone.
3. If password-protected, the app decrypts it locally.
4. A verification modal appears listing every parsed trade with charges allocated per trade.
5. Make any manual corrections if desired, then tap **Confirm & Save All**.

### Step 5: Recording Mutual Fund Investments
1. Navigate to the **Mutual Funds** tab and tap **+ MF Trade**.
2. Type in the scheme name or AMFI scheme code. Select the scheme from the suggestions.
3. Use the built-in helper buttons:
   * Tap **Calc Units** to calculate units from an investment amount.
   * Tap **Est. Stamp Duty** to calculate applicable stamp duties.
4. Tap **Save Trade**.

### Step 6: Updating Holdings Prices & NAVs
1. To fetch prices from public online sources, tap **Sync Market Prices** on the Dashboard or Stocks tab.
2. Alternatively, tap **Batch Update Prices** to manually type current prices or NAVs in a single scrollable form and save all at once.

### Step 7: Executing a Stock Split or Bonus
1. When a company announces a corporate action, navigate to **Stocks** > **Corporate Actions**.
2. Tap **New Action**. Select the action type:
   * **Stock Split / Reverse Split**: Enter the ratio (e.g., `1:2` or `1:5`).
   * **Bonus Issue**: Enter the bonus ratio (e.g., `1:1` for one free share per share held).
   * **Demerger**: Select target and new spinoff stock, plus the cost allocation percentage.
3. Review the **Live Impact Preview** to verify the math, then tap **Apply Corporate Action**.

### Step 8: Recording Cash Dividends & AMC Charges
* **Dividends**: Go to the **Stocks** tab, open the **Dividends** sub-tab, tap **+ Dividend**, select the stock, and record the amount per share.
* **One-Time Charges**: Go to **History** > **Charges**, tap **+ Charge** to record demat maintenance fees, account charges, or advisory subscriptions. These automatically adjust your total net portfolio returns.

### Step 9: Backing Up Your Data
1. Go to the **Config & Logs** tab.
2. Tap **Export Database to CSV** to create a backup file and save it to Google Drive, WhatsApp, or local phone storage.
3. Use the **Auto-Backup & Restore** modal to inspect rolling automatic snapshots or restore past states at any time.

---

## ❓ Frequently Asked Questions (FAQ)

#### Q: Where is my data saved?
**A:** Exclusively inside your phone's native file system in an isolated SQLite database (`finztrack.db`). Nothing is stored in the cloud.

#### Q: Will my data be lost if I update the app?
**A:** Standard Android APK updates (installing a newer APK over the existing one with the same package name `com.finztrack`) preserve all internal SQLite data. However, as best practice, always tap **Export Database to CSV** before updating.

#### Q: Does FinzTrack require a subscription or paid plan?
**A:** No. FinzTrack is 100% self-contained and free of recurring subscription charges or hidden locks.

#### Q: Why does Android show "Play Protect: Unrecognized App" during APK install?
**A:** When an APK is downloaded directly from GitHub rather than Google Play Store, Android displays a standard warning for sideloaded applications. You can safely tap *"More details"* > *"Install anyway"*.

---

*FinzTrack v1.8.0 — Precision Financial Tracking with Uncompromised Privacy.*
