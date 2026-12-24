# Data collection status

Last run: Thu 24 Dec 2026, 06:57 IST

| Step | Result | Rows | Note |
|---|---|---|---|
| index_pe_history | FAILED | 0 | RuntimeError: no index P/E data downloaded |
| index_archive | OK | 0 | 0 new days, 0 days left, 98 holidays/missing |
| classification | OK | 750 | NSE quote API blocked (https://www.nseindia.com/api/NextApi/apiClient/GetQuoteApi?functionName=getSymbo); used Yahoo industry for 750 |
| shareholding | FAILED | 0 | RuntimeError: shareholding API failing: https://www.nseindia.com/api/corporate-share-holdings-master?index=equities&symbol=ABB -> HTTP 403 [curl_cffi] |
| results_history | OK | 0 | backfill complete; repair fixed 0/0 quarters |
