# Status memo (Checkpoint 1)

**What we picked and why.** We chose Seed 7: do analyst upgrades and downgrades move stock prices, and does the broker matter? We picked it because we hear about rating changes from the big banks all the time and wanted to know whether they are useful for our own investing, or whether the market has already priced them in by the time they are public. The data is free (Yahoo Finance through `yfinance`), and the method is the event study from HW6, so we could build on something we had already done.

**What the proof of concept got, and what broke.** Our first version covered five companies (AAPL, MSFT, AMZN, JPM, NVDA) from 2021 on: 138 upgrades and downgrades, grouped into 121 stock-day episodes. Measured against SPY over the three days around each call, upgrades averaged about +2.4% and downgrades about −1.7%. Several things broke or were missing. The script imported a notebook-only package, so it failed on a fresh machine. Every run downloaded the data again, so the numbers changed from run to run. Our earnings comparison averaged upgrades and downgrades together, which made it meaningless. And with only five companies, most brokers had one or two calls, so we could not say anything about whether the broker matters. The prototype is kept in `dev/`.

**Questions for Professor Bowen.**

1. Yahoo's rating history has holes for some companies (for example, no Meta records at all for 2025). Is disclosing the gaps enough, or should we drop those companies?
2. For "does the broker matter", we rank only brokers with at least 10 calls and our tests find no detectable difference between them. Is "we cannot tell brokers apart" an acceptable main finding, or should we look for a larger sample?
3. Our earnings flag covers one day before to two days after an earnings announcement. Is that the right width, or would you use something else?

# Current status (updated November 28, 2026)

**What v1 contains.** The full sample is done: 50 large firms (S&P 500 members at the end of 2020, ranked by 2020 trading volume), with 1,548 upgrades and downgrades from January 2021 to October 2026. `python run_all.py` rebuilds every table and figure from the saved data in about a minute, without downloading anything, and ends with hand checks. On clean episodes (no earnings report nearby and no other call on the stock), upgrades are followed by +1.74% and downgrades by -1.29% over the three days around the call. Calls that land on an earnings report look much bigger, which is why we take them out. Our tests cannot tell brokers apart. The dashboard shows all of this, and every number on it is read from `outputs/tables/`.

**What has been checked.** We answered the Checkpoint 2 audit (`audits/03_audit_response.md`), ran our own skeptical review of v1 (`audits/04_self_audit_v1.md`) and answered all 11 of its findings (`audits/05_self_audit_response.md`). The Checkpoint 3 audit (`audits/06_instructor_audit.md`) has one finding, which this section answers (`audits/07_audit_response.md`).

**What is left before December 1, and who owns it.**

| Task | Owner |
|---|---|
| Presentation slides (9 to 10 minutes), saved in `presentation/` and linked in the Team Projects sheet | Landon Krane and Jason Thomas |
| Speaker notes and a practice run with all four of us | All four |
| Q&A prep: every teammate can explain each step of the pipeline | All four |
| Check the live dashboard loads before class | Benjamin Moldovsky |
| Respond to any final audit findings | Benjamin Moldovsky |
