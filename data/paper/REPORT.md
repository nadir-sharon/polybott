# Polybot report: PAPER mode

_Updated 2026-11-29T03:37:35+00:00 UTC_

## Scoreboard

| | |
|---|---|
| Starting bankroll | $20.00 |
| Cash now | $14.10 |
| In open bets (at cost) | $6.55 (3 bets) |
| Realized profit/loss | **$0.64** |
| AI research spent | $26.37 |
| Profit after AI costs | **-$25.72** |
| Settled bets | 2 (1 won, win rate 50%) |

## Is the AI better than the market?

Brier score on every resolved market the AI studied (lower is better; 0.25 = coin flip).
This is the number that matters: if the AI isn't beating the market here, wins are luck.

- Resolved forecasts: **69**
- AI Brier: **0.195**
- Market Brier: **0.180**

## Open bets

| Opened | Side | Cost | Price | AI / market | Ends | Market |
|---|---|---|---|---|---|---|
| 2026-11-29T00:06 | NO | $2.13 | 0.41 | 0.17 / 0.59 | 2026-11-30 | [Will voter turnout be 70% or higher in the 2026 Spanish general electi](https://polymarket.com/event/spain-general-election-turnout) |
| 2026-11-27T00:19 | YES | $1.38 | 0.19 | 0.80 / 0.19 | 2026-12-01 | [Will it be confirmed that a software or configuration error caused the](https://polymarket.com/event/what-technical-failure-caused-the-faas-nationwide-ground-stop) |
| 2026-11-18T00:20 | NO | $3.04 | 0.59 | 0.07 / 0.41 | 2026-11-22 | [US x Iran Effective Ceasefire by November 22?](https://polymarket.com/event/us-x-iran-effective-ceasefire-begins-by-2-week-pause-20261108) |

## Settled bets (latest 20)

| Closed | Side | Cost | P/L | Market |
|---|---|---|---|---|
| 2026-11-17T21:48 | NO | $2.94 | $2.11 | US x Iran Effective Ceasefire by November 15? |
| 2026-11-16T05:02 | NO | $1.46 | -$1.46 | Will Gemini Carbon be released between November 9 and November 15, 202 |

## Latest AI research (10)

- **Will Elon Musk post 240-259 tweets from November 24 to December 1, 2026?**  
  AI 0.30 (low) vs market 0.12 → AI confidence low: not trading on it  
  _I couldn't find a live tracker count for this window. Estimates from the November pace (about 35–40 a day, with a Thanksgiving-week slowdown) center the weekly total near 250–260, so the 240–259 bucket is plausible but far from certain._
- **Will PSOE win the most seats in the 2026 Spanish general election?**  
  AI 0.20 (medium) vs market 0.27 → AI 0.20 vs market 0.27: agrees with market  
  _The election is today, and no results were available. Nearly all polls show the PP ahead of PSOE by about 2–3 points and 10–15 seats. PSOE was closing the gap, and polls overstated the PP in 2023, so an upset is plausible but not the base c_
- **Will Pedro Sánchez be the next Prime Minister of Spain?**  
  AI 0.13 (medium) vs market 0.12 → AI 0.13 vs market 0.12: agrees with market  
  _Spain votes on 29 November 2026, and nearly all polls show the PP ahead with a likely PP–Vox majority, which would make Feijóo the next PM. Sánchez would need a polling miss plus a successful investiture vote, and I assume a re-investiture _
- **Will voter turnout be 70% or higher in the 2026 Spanish general election?**  
  AI 0.17 (medium) vs market 0.59 → edge found  
  _The official figure is votes cast over all registered voters, including Spaniards abroad, and was 66.59% in 2023. With a larger, low-turnout CERA roll, reaching 70% needs resident turnout of about 74–74.5%, versus a poll-based projection of_
- **Will Alberto Núñez Feijóo be the next Prime Minister of Spain?**  
  AI 0.73 (medium) vs market 0.88 → NO edge +0.040 after fees < 0.05  
  _Spain votes on 29 Nov 2026 and most polls show the PP ahead, with PP plus Vox at about 187–195 seats against the 176 needed. Feijóo would almost certainly need Vox's support, and the 2023 polls overstated the right, so a Sánchez comeback is_
- **Will PP win the most seats in the 2026 Spanish general election?**  
  AI 0.82 (medium) vs market 0.73 → AI 0.82 vs market 0.73: agrees with market  
  _The election is today and no results are in. Most private polls give PP a lead of several points and a seat advantage, while the CIS and a near-tie 40dB poll leave a real chance PSOE finishes first. I estimate PP wins the most seats at abou_
- **Will Puma Shen win the next Taipei Mayor election?**  
  AI 0.40 (low) vs market 0.44 → AI confidence low: not trading on it  
  _No results were available at the time of searching. Final pre-blackout polls were split, with Shen ahead in four and Chiang ahead in three, mostly within the margin of error. Chiang's incumbency and Taipei's KMT lean, plus TPP support, give_
- **Will Puma Shen win the 2026 Taipei Mayoral Election by 8% or more?**  
  AI 0.07 (medium) vs market 0.13 → AI 0.07 vs market 0.13: agrees with market  
  _The race was polled as roughly a toss-up, with a spread from Chiang +6 to Shen +15 on raw numbers. The most careful turnout-adjusted estimate ranged from Shen +3.7 to Chiang +4.2. An 8-plus-point Shen win would need a large polling miss in _
- **Will Pedro Sánchez be the next Prime Minister of Spain?**  
  AI 0.08 (medium) vs market 0.12 → AI 0.08 vs market 0.12: agrees with market  
  _Spain votes on 29 Nov; nearly all polls show a PP-Vox absolute majority (~187-195 seats) and Sánchez's bloc around 150-158. Sánchez would need a large polling miss like 2023 to be re-invested, so the chance is low but not negligible._
- **Will Chiang Wan-an win the next Taipei Mayor election?**  
  AI 0.57 (low) vs market 0.56 → AI confidence low: not trading on it  
  _The election is on Nov 28 and no results were available when I searched. Final polls split roughly evenly between Chiang and Shen. KMT/TPP fundamentals and incumbency give Chiang a slight edge, but Shen had strong late momentum._

## Activity log (latest 40)

```
2026-11-28T23:05:10+00:00  [scan] 41 markets pass filters, 38 not recently researched
2026-11-28T23:05:10+00:00  [budget] daily AI budget $1.00 reached (spent $1.09)
2026-11-28T23:35:11+00:00  === run start (paper mode) cash $16.23, 2 open ===
2026-11-28T23:35:15+00:00  [scan] 43 markets pass filters, 40 not recently researched
2026-11-28T23:35:15+00:00  [budget] daily AI budget $1.00 reached (spent $1.09)
2026-11-29T00:05:17+00:00  === run start (paper mode) cash $16.23, 2 open ===
2026-11-29T00:05:20+00:00  [scan] 45 markets pass filters, 42 not recently researched
2026-11-29T00:05:20+00:00  [research] Will PP win the most seats in the 2026 Spanish general election?
2026-11-29T00:05:33+00:00  [decide] AI 0.82 (medium) vs market 0.73 -> skip: AI 0.82 vs market 0.73: agrees with market
2026-11-29T00:05:33+00:00  [research] Will Alberto Núñez Feijóo be the next Prime Minister of Spain?
2026-11-29T00:05:50+00:00  [decide] AI 0.73 (medium) vs market 0.88 -> skip: NO edge +0.040 after fees < 0.05
2026-11-29T00:05:50+00:00  [research] Will voter turnout be 70% or higher in the 2026 Spanish general election?
2026-11-29T00:06:16+00:00  [decide] AI 0.17 (medium) vs market 0.59 -> TRADE NO: edge found
2026-11-29T00:06:16+00:00  [order] PAPER BUY NO 5.05 sh @ 0.410 = $2.13  (edge +0.132)  Will voter turnout be 70% or higher in the 2026 Spanish gene
2026-11-29T00:36:17+00:00  === run start (paper mode) cash $14.10, 3 open ===
2026-11-29T00:36:21+00:00  [scan] 47 markets pass filters, 40 not recently researched
2026-11-29T00:36:21+00:00  [research] Will Pedro Sánchez be the next Prime Minister of Spain?
2026-11-29T00:36:35+00:00  [decide] AI 0.13 (medium) vs market 0.12 -> skip: AI 0.13 vs market 0.12: agrees with market
2026-11-29T00:36:35+00:00  [research] Will PSOE win the most seats in the 2026 Spanish general election?
2026-11-29T00:36:44+00:00  [decide] AI 0.20 (medium) vs market 0.27 -> skip: AI 0.20 vs market 0.27: agrees with market
2026-11-29T00:36:44+00:00  [research] Will Elon Musk post 240-259 tweets from November 24 to December 1, 2026?
2026-11-29T00:37:05+00:00  [decide] AI 0.30 (low) vs market 0.12 -> skip: AI confidence low: not trading on it
2026-11-29T01:07:06+00:00  === run start (paper mode) cash $14.10, 3 open ===
2026-11-29T01:07:10+00:00  [scan] 46 markets pass filters, 36 not recently researched
2026-11-29T01:07:10+00:00  [budget] daily AI budget $1.00 reached (spent $1.06)
2026-11-29T01:37:11+00:00  === run start (paper mode) cash $14.10, 3 open ===
2026-11-29T01:37:15+00:00  [scan] 52 markets pass filters, 42 not recently researched
2026-11-29T01:37:15+00:00  [budget] daily AI budget $1.00 reached (spent $1.06)
2026-11-29T02:07:16+00:00  === run start (paper mode) cash $14.10, 3 open ===
2026-11-29T02:07:20+00:00  [scan] 51 markets pass filters, 41 not recently researched
2026-11-29T02:07:20+00:00  [budget] daily AI budget $1.00 reached (spent $1.06)
2026-11-29T02:37:21+00:00  === run start (paper mode) cash $14.10, 3 open ===
2026-11-29T02:37:24+00:00  [scan] 50 markets pass filters, 40 not recently researched
2026-11-29T02:37:24+00:00  [budget] daily AI budget $1.00 reached (spent $1.06)
2026-11-29T03:07:26+00:00  === run start (paper mode) cash $14.10, 3 open ===
2026-11-29T03:07:29+00:00  [scan] 50 markets pass filters, 40 not recently researched
2026-11-29T03:07:29+00:00  [budget] daily AI budget $1.00 reached (spent $1.06)
2026-11-29T03:37:31+00:00  === run start (paper mode) cash $14.10, 3 open ===
2026-11-29T03:37:35+00:00  [scan] 54 markets pass filters, 44 not recently researched
2026-11-29T03:37:35+00:00  [budget] daily AI budget $1.00 reached (spent $1.06)
```
