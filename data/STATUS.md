# Data collection status

Last run: Wed 02 Dec 2026, 04:29 IST

| Step | Result | Rows | Note |
|---|---|---|---|
| index_pe_history | OK | 26 | 26/49 indices ok; missing: NIFTY SMALLCAP 250, NIFTY MICROCAP 250, NIFTY PRIVATE BANK, NIFTY FINANCIAL SERVICES, NIFTY FINANCIAL SERVICES EX-BANK, NIFTY CAPITAL MARKETS, NIFTY MIDSMALL FINANCIAL SERVICES, NIFTY HEALTHCARE INDEX |
| index_archive | OK | 169 | 1 new days, 0 days left, 97 holidays/missing |
| classification | OK | 751 | NSE quote API blocked (https://www.nseindia.com/api/quote-equity?symbol=CIPLA -> HTTP 403 [curl_cffi]); used Yahoo industry for 751 |
| shareholding | OK | 0 | 0 new filings parsed, 0 errors |
| results_history | OK | 385 | backfill complete; repair fixed 385/385 quarters |
