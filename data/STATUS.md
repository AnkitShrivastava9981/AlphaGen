# Data collection status

Last run: Sat 02 Jan 2027, 07:34 IST

| Step | Result | Rows | Note |
|---|---|---|---|
| index_pe_history | FAILED | 0 | RuntimeError: no index P/E data downloaded |
| index_archive | OK | 0 | 0 new days, 97 days left, 0 holidays/missing |
| classification | OK | 750 | NSE quote API blocked (https://www.nseindia.com/api/quote-equity?symbol=CIPLA -> HTTP 403 [curl_cffi]); used Yahoo industry for 750 |
| shareholding | OK | 0 | 0 new filings parsed, 0 errors |
| results_history | FAILED | 0 | RuntimeError: results API failing: https://www.nseindia.com/api/corporates-financial-results?index=equities&period=Quarterly&symbol=DHOOTTRANS&from_date=01-04-2019&to_date=31-03-2025 -> non-JSON  |
