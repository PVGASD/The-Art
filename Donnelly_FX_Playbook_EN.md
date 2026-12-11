# Donnelly FX Playbook · Standalone edition

**How to use this file.** Add it to project knowledge or attach it to a conversation. Ask your assistant to apply the Donnelly FX Playbook in this file to the scenario you provide. The full workflow and reference material are included below.

Act as a critical reviewer of trading decisions. Respond in the user's language. Use Brent Donnelly's *The Art of Currency Trading* as the source. Cite the chapter and section or figure so readers can locate the material across editions.

## Choose the workflow

- Before a session or news release, read **Context, expectations, and price reactions**. Build scenarios around the market's expectations before the outcome is known.
- When given a chart or trade idea, read **Seven setups**. Select a pattern supported by the evidence. Consider whether any setup qualifies.
- For trade history, position sizing, or adapting a setup to gold, read **Risk, journaling, and testing**. For gold, also read the source setup.

## Make the decision

1. Identify the instrument, price source, data cutoff and time zone, trading session, observation timeframe, and thesis horizon. Label hypothetical inputs in exercises. For current analysis, use timestamped data from verifiable sources. Name the missing fields and continue with the analysis the inputs support.
2. Write one falsifiable sentence that identifies what the market expects, what could change that expectation, who might have a reason to reposition, and what price must do within a specified time. Mark flow as unknown when only price is observable.
3. Distinguish **Observation** (what the data show), **Interpretation from the book** (chapter or section), and **Application hypothesis** (a proposed rule). Preserve the original market, timeframe, and sample size when citing the author's statistics. If fundamental analysis (FA) and technical analysis (TA) conflict, state what would resolve the conflict. Count indicators driven by the same move as overlapping evidence.
4. For each idea, specify the trigger, invalidation level or event, deadline, execution costs, and conditions for staying flat. Distinguish the invalidation level from the exit price that could actually be filled. Calculate position size only when the required inputs are available. Keep order placement outside this workflow.
5. End with the decision that fits the request: **qualifies under the hypothesis / wait for confirmation / pass / insufficient data**. Name the next observation that could change that decision. In reviews, use the decision recorded before entry and hide subsequent price action until the decision has been assessed.

## Short response format

**Thesis and horizon** · **Evidence available at the decision time** · **Mechanism and source** · **Contrary evidence** · **Trigger / invalidation / deadline / costs** · **Decision and journal entry**. Use the fields relevant to the request. A market-history exercise can end with the lesson drawn from the evidence.

---

# Context, expectations, and price reactions

| Trading-desk question | Application and source |
|---|---|
| Who might need to trade now? | Identify both currencies, the quotation direction, active trading hours, relevant events, and liquidity. The same price move may be routine in a liquid session and difficult to trade in a thin market. Distinguish hedging, rebalancing, and speculation. A single candle gives no basis for identifying the buyer. Chapters 2–4, *The Players*, *Understand Time of Day*, and *Understand Jump Risk*. |
| What is being repriced? | Compare the two economies' relative outlooks, expected rate paths, and domestic and global drivers. Pick the pair that expresses the thesis most clearly. Distinguish long-run valuation from a catalyst relevant to the holding period. Chapter 5, *Domestic Drivers* and *Long-Run Determinants of Currency Values*. |
| How large was the surprise? | Record the pre-release consensus, forecast range if available, actual print, revisions, report details, and price immediately before the release (NewsPivot). Observe the initial move, the levels it holds, and any pivot retest. Leave unverified details blank when only the headline is available. Chapter 10, *Trade the Extreme Data* and *Beat the Algos! Going the Other Way after Economic Data*. |
| Do two assets that have diverged need to converge? | State the economic mechanism, expected direction, which variable leads, and why the market cares now. Check asset-specific drivers on both sides. The gap may close because the leader reverses. Define invalidation on the instrument being traded. Chapter 8, *Understand the Regime and Relevant Correlations* and *A Note on Stop Losses and Discipline*. |
| Do market participants agree, and have they positioned accordingly? | Distinguish survey views from actual positions. Check changes, reporting lag, and coverage in Commitments of Traders (COT) data. Extreme positioning can persist. Look for a catalyst and a price response before inferring that traders are trapped. Chapter 9, *Positioning and Sentiment*. |

## Four situations to distinguish

- **A release outside the forecast range.** Chapter 10 looks for surprises large enough to make investors revise expectations after the first algorithmic response. Compare the move with the size of the surprise and the backdrop. Reassess the continuation thesis if price quickly gives back the entire move.
- **A strong headline whose details change the interpretation.** In the Australian employment example, the market bought AUD after a large print. Later information about the statistical method weakened the signal. Record the two information timestamps separately. In a replay, use the methodology detail only after it became available. Chapter 10, figure 10.7.
- **Clear news followed by a move in the opposite direction.** In the Canadian CPI example, USDCAD initially fell and then returned to its pre-release price. That return and the behavior around the NewsPivot add evidence about supply and demand. The cause may remain unknown. If the initial move extends and holds, the reversal scenario still lacks a trigger. Chapter 10, figures 10.8–10.9.
- **Signaled policy change versus a genuine surprise.** Compare a Reserve Bank of New Zealand hike after months of guidance with an unexpected Bank of Canada cut. The implications of a policy headline depend on what was already priced in. Donnelly favors trading with the direction of a genuine policy shock. Check pre-meeting pricing, follow-up communication, liquidity, and costs before applying the idea. Chapters 5 and 10, figures 10.1–10.2.

**Intermarket example.** In the January 2012 USDCAD example, oil suggested the trade and interest rates and other factors helped test the thesis. USDCAD subsequently fell while oil barely moved. This outcome illustrates one possible mechanism. With new data, also ask what could explain the divergence without requiring FX to catch up. Chapter 8, *January 2012*, figures 8.14–8.18.

---

# Seven setups from Chapter 7

Use the setup names to find the corresponding sections in the book. The recognition criteria paraphrase the book and the questions apply them to trade review. Start with Chapter 6's groundwork. Determine whether the market is trending or ranging, identify support and resistance, and mark technical levels before choosing a trade.

| Source section, Chapter 7 | Context and signals Donnelly looks for | Invalidation or reason to stay flat |
|---|---|---|
| 1. Slingshot Reversal | Price breaks a previously watched level, draws in breakout traders, and returns to the prior range. The new extreme marks a point where the thesis would fail. USDJPY moved above 114.50 to 114.73 and then reversed, figure 7.1. | Was the level marked before the session? A breakout that continues to hold still lacks the return to range. A wick at a level chosen after the event offers weak evidence. |
| 2. Shooting Stars and Hammers | For a countertrend thesis, wait for a rejection candle showing that the dominant side is losing momentum. In the Dollar Index example, Donnelly waited for the hammer to complete so its low could anchor risk, figures 7.2–7.4. | Has the candle closed on the intended timeframe? A break through its extreme invalidates the candle-based entry premise. |
| 3. Extreme Deviation from a Moving Average | Donnelly monitors how far spot is from its 100-hour moving average. The roughly 1% level reflects his USDCAD experience in the example, figure 7.5. Use the deviation to flag an overstretched move, time an existing idea, or take profits. | Could news sustain the trend? The moving average can catch up as price moves sideways, leaving a mean-reversion trade unprofitable. |
| 4. Volume Spike at a Price Extreme | A relative volume spike at a price extreme can indicate capitulation buying or selling. In the USDJPY example, Donnelly used futures volume as a proxy and waited for two or three 30-minute bars with lower volume before assessing a recovery, figure 7.6. | What is the volume source and which session is the baseline? If price keeps setting extremes on high volume, the forced flow may still be active. |
| 5. Broken Triangles | Price breaks a triangle boundary and the breakout fails. In the bullish AUDUSD example, Donnelly passed on the downside break and waited for a close back inside before considering a long, figures 7.7–7.9. | Were the triangle and its boundaries identified before the first break? Continued acceptance outside the triangle leaves the failure pattern unconfirmed. |
| 6. Double and Triple Top | Repeated tests of the same high zone offer an entry near a definable invalidation level. In the USDCAD example, the oil thesis, policy backdrop, and moving-average deviation accompanied repeated failures around 1.4000, figures 7.10–7.11. | Does risk still fit once spread and a buffer are included? If price breaks and holds above the zone, discard the short thesis tied to those highs. |
| 7. Sunday Gaps | Weekend news and opening order imbalances can push price too far. As liquidity returns, price may retrace to Friday's close. See the EUR and TRY examples, figures 7.12–7.13. | Are executable bid and ask prices available? Did the news change the policy regime? In Donnelly's historical sample of 20 FX gaps, 85% returned to the prior close within two days. The statistic describes that sample and supplies neither a forward probability nor a net return after costs. |

**Combination setups.** A hammer and a false breakout can describe the same rejection. Identify what information is genuinely new, such as rate expectations or the response to news. Treat two descriptions of one candle as overlapping evidence, without multiplying probabilities. See Chapter 7, *Combo Setups*. The treatment of overlapping evidence is a playbook convention.

---

# Risk, journaling, and testing

## Before sizing a position

Chapter 11, *Understand Free Capital*. Identify how much capital can still be lost before hitting the limit that requires trading to stop. In the author's example, managing 100 million with a 10 million loss limit gives a maximum loss budget of 10 million. Check whether the limit is fixed or trails peak equity, identify the risk measurement period, and account for the combined risk of positions exposed to USD. Record equity, margin-based buying power, remaining loss budget, and the amount available for a single trade as distinct values.

Chapter 12, *Determine Position Size*, *Stop Losses*, and *Take Profits*. Set the thesis invalidation level before sizing. Use the account currency consistently. For a linear contract, estimate the loss per lot by multiplying the number of ticks from entry to the expected exit by the loss value per tick per lot, then add fees and expected slippage. Use the correct bid or ask for each side and count the spread once. Divide the cash risk budget by the loss per lot and round down to the lot increment. Check minimum lot size, margin, and gap exposure. Provide the formula only when tick size, tick value, currency, or contract specifications are missing. For a cent account, verify the broker's balance and P&L units before converting.

## Review the decision

- Chapter 11, *Track and Analyze Your P&L*, *Rolling Drawdown*, and *Keep a Trading Journal*. Before entry, record the time, setup, thesis, observed trigger, evidence that would change your view, and planned risk. Afterward, record fills, costs, net result, and deviations from the execution plan. Group observations by setup, session, and market regime. Include losing days and opportunities passed over.
- Chapter 12, *Process versus Outcome*. Score planning, adherence, and execution before viewing P&L. A profitable trade held beyond its stop still breached the process. A losing trade executed as planned is a valid observation.
- Chapters 13–14, *Trades One Time Horizon*, *Happy to Be Flat*, and *Directional Bias*. Keep the original horizon. If the user wants to turn a losing intraday trade into a longer-term position, ask what evidence changed and log it as a new decision. Check whether added indicators merely defend an existing view.
- Chapter 15, *How to Avoid Overtrading* and *Trading Slumps*. Donnelly recounts that reminders on his desk failed to curb trading out of boredom. He distinguishes small exploratory trades from high-conviction opportunities. This comes from his personal trading-desk experience. In reviews, measure the after-cost P&L of impulsive trades on its own and record how often rules were broken. A simulated account can support this investigation. During a losing streak, distinguish ordinary variance, a changed market environment, and declining discipline before revising the system.
- Chapter 16 and the appendix, *Brent Donnelly’s 25 Rules of FX Trading*. Use these to review capital preservation, adaptability, discipline, time horizons, opportunity selection, and personal endurance.

## Adapt to XAUUSD M5 as a testable hypothesis

1. Choose **one mechanism** and define it before looking at subsequent prices. For example, record the Asian-session high and the session end in advance. Test a rule that requires a completed M5 candle to close back below the high after breaking it. Use a high that was observable at the decision time. This quantification of the slingshot is a playbook hypothesis.
2. Check what changes when moving from FX to a gold CFD, including trading hours, server time zone, bid and ask, spread, and volume source. If using Exness tick volume, describe it as the number of price updates on that feed. If using gold futures as a reference, align timestamps and contract maturities. Build a 100-hour moving average from 100 completed H1 bars. Treat an average of 100 M5 bars as a separate variant. For divergence involving USD or yields, specify the expected sign and observation period first.
3. Specify entry, invalidation, time-based exit, exclusions, and fill simulation before testing. For example, observe the signal at the close, simulate selling at the next available bid, and buy back at the ask. If a single bar touches both the stop and target and their order is unknown, mark the case ambiguous or use tick data. Record how it was handled.
4. Compare with a control from the same session and a similar volatility regime. For example, compare all breaks above the high with the subset that closes back inside the range. Split the data chronologically into a design period and an independent test period. Lock the thresholds before examining the later sample. Retain losing trades and news days and report the number of variants tried.
5. Report the sample size, win rate, average win and loss, net expectancy in R (net P&L divided by initial cash risk), drawdown, and sensitivity to costs. If the input is a screenshot or anecdote, return a test plan and state the data needed. Describe performance only within the scope of the observed sample.

**Example with missing inputs.** “Gold just broke above the Asian-session high on M5. The candle has 90 seconds left and the spread is unknown.” **Wait for confirmation.** Record the marked high and the bar-close time. The close-based variant still needs a return below the high. The available inputs are insufficient to estimate costs or size. If the candle closes above the high, pass on this short scenario. The source mechanism is *Slingshot Reversal*, Chapter 7. The M5 closing rule is the playbook hypothesis.
