# Data collection status

Last run: Fri 04 Dec 2026, 22:00 IST

| Step | Result | Rows | Note |
|---|---|---|---|
| universe | OK | 751 | ok |
| prices | OK | 735,077 | 777/778 tickers; full refresh |
| nse_delivery | OK | 3,720 | 5 new day files |
| nse_fo | OK | 1,120 | 5 new day files |
| nse_participant_oi | OK | 25 | 5 new day files |
| nse_fii_dii | OK | 8 | running history |
| nse_deals | OK | 140 | bulk-deals: 7-day API ok; block-deals: 7-day API ok |
| mutual_funds | OK | 739 | 4138 schemes in master; 739 tracked; full refresh |
| macro | OK | 0 | FRED not reachable from GitHub - skipped (Yahoo covers yields, dollar, INR, crude) |
| fundamentals | OK | 750 | 750/751 stocks |
| index_pe_history | OK | 26 | 26/49 indices ok; missing: NIFTY SMALLCAP 250, NIFTY MICROCAP 250, NIFTY PRIVATE BANK, NIFTY FINANCIAL SERVICES, NIFTY FINANCIAL SERVICES EX-BANK, NIFTY CAPITAL MARKETS, NIFTY MIDSMALL FINANCIAL SERVICES, NIFTY HEALTHCARE INDEX |
| index_archive | OK | 146 | 1 new days, 0 days left, 96 holidays/missing |
| classification | OK | 751 | NSE quote API blocked (https://www.nseindia.com/api/quote-equity?symbol=CIPLA -> HTTP 403 [curl_cffi]); used Yahoo industry for 751 |
| shareholding | OK | 0 | 0 new filings parsed, 0 errors |
| sast | OK | 111 | /api/corporate-sast-reg29 |
| results_history | OK | 0 | backfill complete; repair fixed 0/0 quarters |
