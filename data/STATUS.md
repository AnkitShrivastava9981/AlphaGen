# Data collection status

Last run: Sat 26 Dec 2026, 02:06 IST

| Step | Result | Rows | Note |
|---|---|---|---|
| universe | OK | 750 | ok |
| prices | OK | 27,102 | 775/777 tickers; incremental |
| nse_delivery | OK | 3,720 | 5 new day files |
| nse_fo | OK | 896 | 4 new day files |
| nse_participant_oi | OK | 20 | 4 new day files |
| nse_fii_dii | OK | 14 | running history |
| nse_deals | OK | 111 | bulk-deals: 7-day API ok; block-deals: 7-day API ok |
| mutual_funds | OK | 732 | 4120 schemes in master; 732 tracked; appended latest NAVs; backfilled 0 new funds |
| macro | OK | 0 | FRED not reachable from GitHub - skipped (Yahoo covers yields, dollar, INR, crude) |
| fundamentals | OK | 749 | 749/750 stocks |
| index_pe_history | FAILED | 0 | RuntimeError: no index P/E data downloaded |
| index_archive | OK | 0 | 0 new days, 0 days left, 97 holidays/missing |
| classification | OK | 750 | NSE quote API blocked (https://www.nseindia.com/api/quote-equity?symbol=AEGISLOG -> HTTP 403 [curl_cffi); used Yahoo industry for 750 |
| shareholding | OK | 0 | 0 new filings parsed, 0 errors |
| sast | OK | 34 | /api/corporate-sast-reg29 |
| results_history | OK | 0 | backfill complete; repair fixed 0/0 quarters |
