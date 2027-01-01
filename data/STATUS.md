# Data collection status

Last run: Sat 02 Jan 2027, 03:55 IST

| Step | Result | Rows | Note |
|---|---|---|---|
| universe | OK | 750 | ok |
| prices | OK | 735,422 | 776/777 tickers; full refresh |
| nse_delivery | OK | 3,720 | 5 new day files |
| nse_fo | OK | 1,138 | 5 new day files |
| nse_participant_oi | OK | 25 | 5 new day files |
| nse_fii_dii | OK | 16 | running history |
| nse_deals | OK | 98 | bulk-deals: 7-day API ok; block-deals: 7-day API ok |
| mutual_funds | OK | 732 | 4128 schemes in master; 732 tracked; full refresh |
| macro | OK | 0 | FRED not reachable from GitHub - skipped (Yahoo covers yields, dollar, INR, crude) |
| fundamentals | OK | 749 | 749/750 stocks |
| index_pe_history | OK | 26 | 26/49 indices ok; missing: NIFTY SMALLCAP 250, NIFTY MICROCAP 250, NIFTY PRIVATE BANK, NIFTY FINANCIAL SERVICES, NIFTY FINANCIAL SERVICES EX-BANK, NIFTY CAPITAL MARKETS, NIFTY MIDSMALL FINANCIAL SERVICES, NIFTY HEALTHCARE INDEX |
| index_archive | OK | 169 | 1 new days, 97 days left, 0 holidays/missing |
| classification | OK | 750 | NSE quote API blocked (https://www.nseindia.com/api/quote-equity?symbol=CIPLA -> HTTP 403 [curl_cffi]); used Yahoo industry for 750 |
| shareholding | OK | 89 | 4 new filings parsed, 0 errors |
| sast | OK | 7 | /api/corporate-sast-reg29 |
| results_history | FAILED | 0 | RuntimeError: results API failing: https://www.nseindia.com/api/corporates-financial-results?index=equities&period=Quarterly&symbol=DHOOTTRANS&from_date=01-04-2019&to_date=31-03-2025 -> non-JSON  |
