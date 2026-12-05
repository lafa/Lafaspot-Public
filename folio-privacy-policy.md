# Folio App Privacy Policy
 

## Privacy Policy for Folio


This Privacy Policy describes how the Folio mobile application ("Folio", "the App", "we", "us", or "our") handles information when you use the App on Android. Folio is designed as a privacy-first, on-device portfolio tracking and projection tool. We do not operate backend servers that collect, store, or process your personal or financial portfolio data.

### 1. Summary of Our Privacy Practices
- **No Account Required:** You do not need to create an account, register an email address, or sign in to use Folio.

- **Local-Only Portfolio Storage:** All portfolios, account names, holdings, share quantities, cost basis, tax classifications, withdrawal/RMD years, target allocations, and projection settings remain exclusively on your device.

- **No Selling or Sharing of Personal Data:** We do not sell, rent, trade, or share your personal or financial information with third parties.

- **No Advertising or Analytics SDKs:** Folio does not include third-party advertising networks, behavioral tracking SDKs, or cloud analytics libraries.

### 2. Information Stored Locally on Your Device
When you enter information into Folio, it is stored solely inside the App's private local storage on your Android device. Android Auto Backup is explicitly disabled, so Folio does not automatically upload your local portfolio database to cloud backup services. 

### 3. Network Requests & Third-Party Market Data Services

To display current market prices, historical charts, dividend data, ticker search results, and ETF underlying holdings, Folio connects over encrypted HTTPS to public market-data endpoints operated by third parties:

| Third-Party Service | Data Sent by Folio | Purpose |
| :--- | :--- | :--- |
| **Yahoo Finance**<br>(query1.finance.yahoo.com) | Public ticker symbols and symbol search queries only (plus standard network request metadata such as IP address). | Fetch public stock/ETF quotes, historical price series, dividend history, and ticker search results. |
| **U.S. SEC EDGAR**<br>(sec.gov, data.sec.gov, efts.sec.gov) | Public ETF/mutual fund ticker symbols and public CIK/filing identifiers only (plus standard network request metadata such as IP address). | Fetch public Form N-PORT filings to display underlying holdings of ETFs and funds. |

**What is NEVER sent:** Folio never transmits your account names, share counts, cost basis, portfolio dollar values, notes, tax schedules, or personal identity to Yahoo Finance, the SEC, or any developer-owned server. Third-party endpoints independently receive standard internet connection metadata (such as your device's IP address and request headers) as required to deliver HTTPS responses, governed by their own privacy policies.

### 4. Device Permissions & Optional Features
- **Internet & Network State (INTERNET, ACCESS_NETWORK_STATE):** Used strictly to fetch public market data.

- **Biometric Authentication (USE_BIOMETRIC):** Used only if you enable the optional App Lock feature. Authentication is handled entirely by the Android operating system's BiometricPrompt API. Folio never accesses, reads, stores, or transmits your fingerprint, face data, or device PIN.

- **User-Initiated CSV Export & Import (Android Storage Access Framework):** If you choose to export a CSV backup or import a CSV file, Folio uses Android's system file/folder without requesting broad device storage permissions. Folio accesses only the specific file or folder you explicitly select. Any CSV file you export is stored at the location you choose and is managed by you.

### 5. Data Sharing & Disclosure
Because Folio does not collect or transmit your personal or portfolio data to us, we do not share, sell, or disclose user data to advertisers, data brokers, analytics providers, or other third parties, except to the limited extent described in Section 3 when your device requests public market ticker data directly from Third-Party Services.

### 6. Data Retention & Deletion
You have complete control over all data stored in Folio:

Edit or Delete In-App: You may edit or delete individual holdings or entire portfolios inside the App at any time.
Erase All App Data: Clearing Folio's app storage in Android Settings or uninstalling Folio permanently deletes the local database and all saved preferences from your device.
Exported CSV Backups: If you previously saved CSV backup files to a folder on your device or external storage, those files remain under your control until you delete them directly.
### 7. Security
We take reasonable technical measures to help protect the data stored on your device:

- All portfolio records are stored in Android's private application sandbox with Android Auto Backup disabled.

- All network requests to public market data providers use encrypted HTTPS (TLS).

- Folio provides optional on-device biometric/device-credential lock and a one-tap 
Privacy Mode that masks dollar balances on screen.

### 8. Children's Privacy
Folio is a general-audience personal finance and portfolio tracking tool and is not directed to children under the age of 13 (or the minimum digital consent age in your jurisdiction). We do not knowingly collect personal information from children.

### 9. Informational & Financial Disclaimer
Portfolio analytics, dividend estimates, tax-location metrics, and long-term growth or withdrawal projections shown in Folio are for informational and educational purposes only and do not constitute financial, investment, legal, or tax advice.

### 10. Changes to This Privacy Policy
We may update this Privacy Policy from time to time to reflect changes in Folio's features or applicable legal requirements. Any updates will be posted on this page with an updated Effective Date.

### 11. Contact Us
If you have any questions or concerns about this Privacy Policy or Folio's privacy practices, please contact the developer at support@lafaspot.com.
