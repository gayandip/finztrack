# Privacy Policy for FinzTrack

**Effective Date:** June 15, 2026

FinzTrack ("we," "our," or "the App") is committed to protecting your privacy. This Privacy Policy explains how your information is handled when you use the FinzTrack mobile application.

---

## 🔒 1. 100% Offline and Local Data Storage

FinzTrack is designed with a **privacy-first, local-only architecture**.
* **Your Portfolio Data**: All information regarding your stock holdings, mutual fund investments, cash positions, dividends, realized profits, other gains/losses, and historical transactions is stored locally on your device in a private SQLite database (`finztrack.db`).
* **No Remote Servers**: We do not run, maintain, or connect to any remote servers. Your financial information is never uploaded, synced, or shared with us or any third-party cloud storage service.
* **Full Data Control**: You are the sole custodian of your data. If you delete the App or clear its storage, all your investment history and settings are permanently erased.

---

## 🔑 2. Secure Storage of Sensitive Information

For advanced features such as automatic parsing of password-protected contract notes:
* Any password you provide is stored using your device's native secure hardware storage via Expo's `SecureStore` (which leverages Android Keystore and iOS Keychain).
* Passwords stored in `SecureStore` are encrypted at the operating system level and are never saved in the plain-text SQLite database or included in standard CSV exports.

---

## 🌐 3. Third-Party Network Connections

The App requires an internet connection (using the `INTERNET` permission) to fetch current market prices. This is handled as follows:
* **Yahoo Finance API**: Used to fetch current stock prices, Nifty 50 (`^NSEI`) benchmark history, and USD/INR (`USDINR=X`) exchange rates.
* **MFAPI.in (AMFI Mutual Fund Data)**: Used to fetch Mutual Fund NAVs.
* **Privacy of Requests**: These queries are standard, public HTTPS requests. **No personal identifying information or portfolio holdings are ever sent** to these APIs. The App simply requests prices for the specific symbols/schemes in your portfolio.

---

## 📂 4. Backups and Exported Data

* **CSV Backups**: The App supports manual and automatic CSV backups stored in the device's local application document directory (including Tax Summary CSV exports).
* **Sharing Control**: If you choose to export your backups, the destination (e.g., local storage, email, cloud drive) is entirely managed by you using the operating system's native document picker and share sheets. We have no access to these files.

---

## 🚫 5. No Advertising, Tracking, or Telemetry

* **No Analytics**: We do not use Google Analytics, Firebase, Mixpanel, or any other analytics tools to track your app usage.
* **No Ad Networks**: The App does not contain advertisement SDKs or track you across other apps or websites.
* **No Crash Reporting Uploads**: Crash boundaries run locally to prevent application freezes, but crash logs are not sent to any cloud server.

---

## 🧒 6. Children's Privacy

Since the App does not collect, store, or transmit any user data, it is safe for users of all ages. We do not knowingly collect personal information from children.

---

## ⚖️ 7. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect modifications in App capabilities. Any changes will be updated locally within the code repository or app distribution bundle.

---

## ✉️ 8. Contact Us

If you have any questions, concerns, or feedback regarding this privacy policy or the App's security practices, please contact us.
