# Weekly Supply Squeeze Report — 2026-11-28

Data file: `data/2026-11-28.json` (run_date 2026-11-28, 0 days old). Comparison basis: `reports/squeeze-report-2026-11-21.md` (figures as of 2026-11-20), read from the default branch `claude/weekly-supply-squeeze-geecke`.

## 1. Headline

Copper stays in contango and LME stocks rose again (Easing). Beef is steady. Cocoa and Gulf energy are unclear: the cocoa front price is stale and conflicts with the next contract, and freight rose 12.6% while crude barely moved. Data center spending has no new release.

## 2. Verdict

> **Copper — Easing.** Cash−3M −18.5 vs −6.5 last week, +210 peak (Oct 29); stocks +45.7% over 30 sessions; cash +0.7% w/w.

> **Beef — Steady.** Live 228.125¢ (+0.2% w/w), feeder 331.2¢ (−1.3%); no new Cattle on Feed since Nov 20.

> **Cocoa — Unclear.** Next 5,499 USD/t (+3.9% w/w); front 5,499 dated Nov 23 conflicts with −114 spread; stocks unavailable.

> **Data center spending — no new release since 2026-10-29.**

> **Gulf energy — Unclear.** Brent front 90.84 (+1.0% w/w) vs tanker ETF +12.6%; Hormuz transits 1/day (Nov 22); JKM unavailable.

## 3. Numbers table

"Last week" = 2026-11-21 report (as of 2026-11-20) unless marked. Trend = `series.lme_copper` over 30 sessions (Oct 19 → Nov 27).

| Area | Figure | This week | As of | Last week | Direction | Trend | Source | Tier |
|---|---|---|---|---|---|---|---|---|
| Copper | LME cash | 12,311.5 USD/t | 2026-11-27 | 12,230.5 | +0.7% | 14,496 → 12,311.5 (−15.1%); high 14,675.5 Oct 28; low 11,703 Nov 25 | [Westmetall](https://www.westmetall.com/en/markdaten.php?action=table&field=LME_Cu_cash) | secondary |
| Copper | LME 3-month | 12,330 USD/t | 2026-11-27 | 12,237 | +0.8% | 14,378 → 12,330 (−14.2%) | [Westmetall](https://www.westmetall.com/en/markdaten.php?action=table&field=LME_Cu_cash) | secondary |
| Copper | LME cash−3M spread | −18.5 USD/t (contango) | 2026-11-27 | −6.5 | −12 | +118 → −18.5 (−136.5); peak +210 Oct 29; 5 of last 6 sessions ≤ 0, low −55 Nov 25 | [Westmetall](https://www.westmetall.com/en/markdaten.php?action=table&field=LME_Cu_cash) | secondary |
| Copper | LME stocks | 338,325 t | 2026-11-27 | 332,025 | +1.9% | 232,175 → 338,325 (+106,150, +45.7%); window high | [Westmetall](https://www.westmetall.com/en/markdaten.php?action=table&field=LME_Cu_cash) | secondary |
| Copper | COMEX front price | 5.6005 USd/lb | 2026-11-27 | 5.485 | +2.1% | — | [Yahoo Finance](https://finance.yahoo.com/quote/HG=F/) | secondary |
| Copper | COMEX stocks | no fresh data | — | unavailable | n/a | — | [CME](https://www.cmegroup.com/markets/metals/base/copper.html) | primary (unavailable) |
| Beef | CME live cattle front | 228.125 ¢/lb | 2026-11-27 | 227.7 | +0.2% | — | [Yahoo Finance](https://finance.yahoo.com/quote/LE=F/) | secondary |
| Beef | CME feeder cattle front | 331.2 ¢/lb | 2026-11-27 | 335.425 | −1.3% | — | [Yahoo Finance](https://finance.yahoo.com/quote/GF=F/) | secondary |
| Beef | USDA cattle inventory | 94.2M head | 2026-07-24 | 94.2M | no new release since 2026-07-24 | — | [USDA NASS](https://release.nass.usda.gov/reports/catl0726.txt) | primary |
| Beef | USDA heifer retention | 3.8M head | 2026-07-24 | 3.8M | no new release since 2026-07-24 | — | [USDA NASS](https://release.nass.usda.gov/reports/catl0726.txt) | primary |
| Beef | USDA cattle on feed total | 11.6M head | 2026-11-20 | 11.6M | no new release since 2026-11-20 | — | [USDA NASS](https://release.nass.usda.gov/reports/cofd1126.txt) | primary |
| Beef | USDA placements | 1.89M head | 2026-11-20 | 1.89M | no new release since 2026-11-20 | — | [USDA NASS](https://release.nass.usda.gov/reports/cofd1126.txt) | primary |
| Beef | USDA marketings | 1.62M head | 2026-11-20 | 1.62M | no new release since 2026-11-20 | — | [USDA NASS](https://release.nass.usda.gov/reports/cofd1126.txt) | primary |
| Cocoa | ICE front price (CCZ26) | 5,499 USD/t | 2026-11-23 (4 days behind other fields) | 5,150 | +6.8% (not comparable: different dates) | — | [Yahoo Finance](https://query1.finance.yahoo.com/v8/finance/chart/CCZ26.NYB?interval=1d&range=10d) | secondary |
| Cocoa | ICE next price (CCH27) | 5,499 USD/t | 2026-11-27 | 5,294 | +3.9% | — | [Yahoo Finance](https://query1.finance.yahoo.com/v8/finance/chart/CCH27.NYB?interval=1d&range=10d) | secondary |
| Cocoa | ICE front−next spread | −114 USD/t (contango) | 2026-11-23 | −144 | +30 | — | [Yahoo Finance](https://query1.finance.yahoo.com/v8/finance/chart/CCZ26.NYB?interval=1d&range=10d) | secondary |
| Cocoa | ICE certified stocks | no fresh data | — | unavailable | n/a | — | [ICE report 41](https://www.ice.com/report/41) | primary (unavailable) |
| Cocoa | ICCO balance | no fresh data | — | unavailable | n/a | — | [ICCO](https://www.icco.org/statistics/) | primary (unavailable) |
| Data center | Hyperscaler capex guidance | no new release since 2026-10-29 | 2026-10 | no new release since 2026-10-29 | no new release | — | secondary aggregators (not IR pages) | secondary |
| Gulf energy | Brent spot | 91.80 USD/bbl | 2026-11-24 | 92.94 (Nov 17) | −1.2% | — | [FRED DCOILBRENTEU](https://fred.stlouisfed.org/graph/fredgraph.csv?id=DCOILBRENTEU) | primary |
| Gulf energy | Brent front-month | 90.84 USD/bbl | 2026-11-27 | 89.95 | +1.0% | — | [Yahoo Finance](https://finance.yahoo.com/quote/BZ=F/) | secondary |
| Gulf energy | Hormuz daily transits | 1 vessel/day | 2026-11-22 | 2 (Nov 15) | −1 | — | [IMF PortWatch](https://services9.arcgis.com/weJ1QsnbMYJlCHdG/arcgis/rest/services/Daily_Chokepoints_Data/FeatureServer/0/query) | primary |
| Gulf energy | Tanker freight ETF | 839.80 USD | 2026-11-27 | 745.77 | +12.6% | — | [Yahoo Finance](https://finance.yahoo.com/quote/BWET/) | secondary |
| Gulf energy | Drybulk freight ETF | 12.84 USD | 2026-11-27 | 12.12 | +5.9% | — | [Yahoo Finance](https://finance.yahoo.com/quote/BDRY/) | secondary |
| Gulf energy | JKM LNG spot | no fresh data | — | unavailable | n/a | — | [S&P Global Platts](https://www.spglobal.com/commodityinsights/en/our-methodology/price-assessments/lng/jkm-japan-korea-marker-gas-price-assessments) | primary (unavailable) |
| Gulf energy | Asia LNG monthly index (not JKM) | 26.637 USD/MMBtu | 2026-09-01 (88 days old: no fresh data) | 26.637 (Sep 1) | same observation | — | [FRED PNGASJPUSDM](https://fred.stlouisfed.org/graph/fredgraph.csv?id=PNGASJPUSDM) | primary |

## 4. What changed

**Copper — contango deepened, stocks kept building.** Cash−3M went from −6.5 to −18.5. It touched −55 on Nov 25 and has printed at or below zero in five of the last six sessions. Stocks added 6,300 t to a window high of 338,325 t, and cash recovered 0.7% off the Nov 25 low of 11,703.

**Cocoa — the price fields disagree.** The next contract (CCH27) rose 3.9% to 5,499 on Nov 27. The front contract (CCZ26) shows the same 5,499 but dated Nov 23, and the spread field dated Nov 23 is −114, which implies CCH27 was 5,613 that day. The data file cannot be reconciled, and searches found no coverage of cocoa for the week explaining the move.

**Gulf energy — freight up again, crude flat.** Tanker ETF +12.6% and drybulk ETF +5.9%, while Brent front rose 1.0% and FRED spot (Nov 24) fell 1.2%. Searches found no dated tanker-rate report for the week to explain the ETF rise. PortWatch's AIS count fell to 1 vessel/day (Nov 22).

**Hormuz shipping status (web).** No source dated after Nov 19 was found. The latest reports describe traffic as "below normal, but not stalled" ([Gulf News](https://gulfnews.com/world/mena/hormuz-shipping-below-normal-but-not-stalled-1.500741839)), continuing attacks on tankers with two confirmed struck around Nov 16 ([Seatrade](https://seatrade-maritime.com/security/tanker-confirmed-struck-in-the-gulf-iran-claims-vlcc-sinking)), and US-facilitated transits of 27.7/day over Nov 12–14 plus dark ship-to-ship transfers on Nov 18 ([UANI](https://www.unitedagainstnucleariran.com/node/46607)). PortWatch's AIS-based count does not capture dark transits and is not comparable with those tallies.

## 5. Transmission map

**Copper (Easing)**

| Layer | Sector | Mechanism | What breaks the link |
|---|---|---|---|
| 3 Bottleneck | Miners | LME stocks +106,150 t in 30 sessions; inflow +6,300 t this week, up from +2,925 t | Prior sources tie the build to metal moving onto LME warrant, not new mine supply. The sign for miner margins is **ambiguous** |
| 4 Access premium | Miners | Cash−3M at −18.5 (contango): no premium for prompt metal | Mine output sells on annual contracts at LME average plus a fixed premium. The daily spread barely enters realized price |
| 4–5 Access / forward test | Fabricators (wire, tube, cable) | Contango and cash 15.1% below the window open lower the cost of prompt metal and of holding stock | Metal-surcharge clauses pass copper cost through. Inventory bought at higher prices produces a holding loss |
| 6 Equity | Miners / fabricators | Last to move | Says nothing about what is priced |

Layer 1 has no trigger: no physical supply event was reported this week.

## 6. Exposed companies

Copper is the only area marked Tightening or Easing. No close dated after Nov 18 could be sourced for Freeport-McMoRan (FCX, NYSE), Southern Copper (SCCO, NYSE) or Mueller Industries (MLI, NYSE), so all three are left out this week rather than printed with a seven-session-old price.

## 7. Ending signals

Nothing is marked Tightening this week.

Signs the copper easing reverses: cash−3M back above +65, or LME stocks falling below 332,025 t. Neither happened as of Nov 27. The weekly stock build sped up to +1.9% from +0.9%.

## 8. Data gaps

- **Fetcher: `source_url` is still wrong on nine Yahoo fields.** `brent_front_month`, `comex_copper_front_price`, `cme_live_cattle_front`, `cme_feeder_cattle_front`, `ice_cocoa_front_price`, `ice_cocoa_next_price`, `freight_tanker_etf` and `freight_drybulk_etf` carry `USD`/`USX` in place of a URL. `ice_cocoa_front_next_spread` has ` | USD` appended. The table links these to the Yahoo pages named in `README.md`. Third week running.
- **Fetcher: cocoa front/next fields are inconsistent.** CCZ26 and CCH27 both read 5,499 but are dated Nov 23 and Nov 27; the Nov 23 spread (−114) contradicts equal prices. CCZ26 is near expiry and may have stopped printing; the fetcher may need to roll to CCH27/CCK27. Cocoa is unassessed until this is fixed.
- **Fetcher: `cme_live_cattle_front` does not name its contract.** Same contract as last week is unconfirmed.
- **Copper:** COMEX warehouse stocks unavailable ("No free machine-readable endpoint verified; CME depository stock reports are Akamai-protected").
- **Beef:** cattle prices are single-source last-traded prices, not CME settlements. Inventory and heifer retention: no new release since 2026-07-24. Cattle on Feed: no new release since 2026-11-20.
- **Cocoa:** ICE certified stocks unavailable ("interactive/licensed report with no free unauthenticated endpoint"). ICCO balance unavailable ("paid publication"). No news found for the week's price move.
- **Data center spending:** no fetcher field. No new quarterly release since Oct 21–29, never confirmed against IR pages.
- **Gulf energy:** JKM spot unavailable ("proprietary S&P Global Platts assessment with no free spot source"). Asia LNG monthly index dated 2026-09-01, 88 days old, not fresh data and not JKM. Brent spot (Nov 24) and front (Nov 27) are three days apart. Hormuz transits (Nov 22) lag a week; no web source on Hormuz dated after Nov 19. The 12.6% tanker ETF rise is unexplained.
- **Exposed companies:** no copper-company close after Nov 18 found; list omitted.
