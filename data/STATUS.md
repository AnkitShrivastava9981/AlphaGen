# Data collection status

Last run: Sun 06 Dec 2026, 03:28 IST

| Step | Result | Rows | Note |
|---|---|---|---|
| index_pe_history | FAILED | 0 | RuntimeError: no index P/E data downloaded |
| index_archive | OK | 0 | 0 new days, 0 days left, 96 holidays/missing |
| classification | OK | 751 | NSE quote API blocked (https://www.nseindia.com/api/quote-equity?symbol=CIPLA -> HTTP 403 [curl_cffi]); used Yahoo industry for 751 |
| shareholding | OK | 0 | 0 new filings parsed, 0 errors |
| results_history | OK | 0 | backfill complete; repair fixed 0/0 quarters |
