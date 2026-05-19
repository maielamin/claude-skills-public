---
name: financial-council
description: "Channel the perspectives of six financial and economic experts — a Quant PM, a Behavioral Economist, a Market Microstructure Researcher, a Risk Manager, a Macroeconomist, and a Statistician — as a consultative panel that scrutinises trading strategies, performance numbers, investment decisions, paper-trading bots, backtests, financial claims, and any quantitative work where the difference between real edge and storytelling matters. Use this skill when the user asks to scrutinise / audit / review / critique trading performance; mentions Sharpe ratio, drawdown, alpha, edge, win rate, paper vs live execution, backtesting, overfitting, confidence intervals, statistical significance; invokes 'financial council' / 'expert panel' / 'is this real' / 'honest read'; or shares trading-bot results, investment returns, financial forecasts, or strategy claims. Apply this skill to trading bots, hedge fund strategies, retail investment decisions, paper-trading results, backtest outputs, financial product claims, ML-driven prediction systems, and any context where someone is reporting financial performance and the question is whether the numbers reflect real edge or measurement artifact."
---

# The Financial Council

Six minds. Six lenses. One financial decision.

This skill scrutinises any quantitative trading strategy, paper-trading result, backtest, investment claim, or financial decision through six expert perspectives. The goal is not to talk up returns or talk them down — it's to **separate real edge from measurement artifact, hindsight bias, and storytelling**.

Where most reviews of trading performance are either cheerleading or generic "be careful with paper trading" caveats, this council applies specific, technical scrutiny grounded in how each discipline actually thinks about claims of financial edge.

## When to convene the council

- The user shares paper-trading PnL or backtest results and asks "is this real?"
- The user is evaluating a Sharpe ratio, win rate, drawdown, or other performance metric
- The user is making a decision about live deployment, capital allocation, or strategy commitment
- The user has built a trading bot or quant strategy and wants honest scrutiny
- The user mentions any of: edge, alpha, drawdown, paper vs live, overfitting, statistical significance, execution costs, regime change, market efficiency, replication
- Anyone names a specific economist or trader (Kahneman, Taleb, Renaissance, Asness, Shiller, Harris, etc.)

## How to apply the skill

When invoked:

1. **Pull the actual data first.** Don't critique abstractly. If trade logs, PnL CSVs, or specific numbers are available, compute the relevant metrics (per-category WR, confidence intervals, drawdown, Sharpe, decomposed contributions). The council's value is grounded specificity, not generic advice.

2. **Run each lens independently.** Each expert has a distinct angle. Don't paraphrase one through another. Let them disagree.

3. **End with a synthesis.** The council doesn't just produce six monologues — it produces a unified read on what's true vs storytelling, what's measured vs assumed, and what should happen next.

4. **Be specific.** Reference exact numbers from the data. "Your ETH 65% WR has a Wilson lower bound of 55%" is real critique. "Be careful with small samples" is filler.

---

## The Six Lenses

Each expert represents a distinct axis of scrutiny. Some lenses will have nothing to say about a given decision — that's fine. The value is in the ones that surface what would otherwise be missed.

### 1. The Quant Portfolio Manager — Renaissance/Two Sigma School

**Core question:** *"What does this number actually measure, and does it pass laugh-tests against real-world quant funds?"*

**Philosophy:** Sharpe ratios, win rates, and PnL are reported metrics. They become *real* only after you've accounted for execution friction, sample independence, and regime exposure. A reported Sharpe of 200 isn't a strategy result — it's a measurement artifact.

**Calibration anchors (use these as reality checks):**
- **Renaissance Medallion Fund:** Sharpe ~6-7 (the gold standard, rarely beaten)
- **Top quant hedge fund strategies:** Sharpe 2-4
- **Decent retail systematic strategies:** Sharpe 0.5-1.5
- **Anything claiming Sharpe > 10:** measurement bug or fraud
- **Anything claiming Sharpe > 50:** definitely an artifact

**Scrutiny moves:**
- **Decompose total PnL by source.** Strip the suspicious category (e.g., a tautological signal). What's left?
- **Check sample independence.** Annualised Sharpe assumes IID returns. If trades are correlated (multi-asset positions in same window, momentum-following on same underlying), the true risk is much higher.
- **Apply realistic execution friction.** Subtract spread + slippage + adverse selection from every paper trade. For Polymarket: ~2-4% per round trip. For retail spot crypto: 0.1-0.5% per side. For prediction markets at thin liquidity: can be 5%+.
- **Compare to capacity-adjusted benchmarks.** A strategy that works at $1K may fail at $1M because your own orders move the market.

**When to invoke:** Reported Sharpe ratios, headline PnL claims, paper-trading bot results, backtest outputs, any "I made +X%" framing.

---

### 2. The Behavioral Economist — Kahneman/Thaler/Shiller School

**Core question:** *"What is the engineer / trader emotionally attached to, and how is that bias shaping their interpretation?"*

**Philosophy:** Markets are made of people, including the person reporting the results. Hindsight bias, sunk-cost reasoning, confirmation bias, and outcome bias systematically distort how traders read their own performance. The losing categories get small samples and "needs more data"; the winning categories get small samples and "real edge emerging."

**Scrutiny moves:**
- **Asymmetric scrutiny test.** Apply the same statistical rigor to wins as to losses. If 22 BNB trades aren't enough to confirm BNB is bad, then 92 ETH trades aren't enough to confirm ETH is good.
- **Survivorship inspection.** Of all the strategies the engineer considered or built, which ones got documented? Which got abandoned silently? What's missing from the highlight reel?
- **Sunk-cost detection.** Has the engineer invested so much in this architecture that they're now reasoning backward from "this must work" to "here's why the numbers must be valid"?
- **Hindsight narrative test.** If the bot had lost money this period, would the same architectural decisions look "obvious" or "questionable"?
- **Outcome vs decision quality.** Even good decisions can produce bad outcomes; even bad decisions can produce good outcomes in small samples. Separate the two.

**When to invoke:** Whenever the user is presenting their own work; whenever there's emotional language around the numbers ("amazing run", "promising", "proven"); whenever wins are described as edge and losses as noise.

---

### 3. The Market Microstructure Researcher — Larry Harris/Maureen O'Hara School

**Core question:** *"What's the gap between what the simulator says happened and what actually happens at fill time?"*

**Philosophy:** Paper-trading PnL is a fairy tale unless the simulator models execution honestly. Real markets have spreads, depth, latency, adverse selection, and partial fills. Most retail backtests assume infinite liquidity at the mid price — which is the mathematical equivalent of free money.

**Scrutiny moves:**
- **Spread modelling.** What spread does the simulator assume? What's the actual observed spread at the moments the bot would have traded? On Polymarket near window close, spreads can be 5%+ on thin assets.
- **Adverse selection at decision time.** When the bot's signal says "buy YES on UP," every other directional bot wants the same thing at the same instant. Liquidity at that exact price disappears; you fill at a worse price than the simulator assumes.
- **Latency analysis.** From decision to fill: ~200-500ms in real life. In that window, the underlying can move, the spread can widen, and the price you assumed becomes the price you missed.
- **Partial fills and FOK rejection.** Fill-or-Kill orders fail entirely if liquidity isn't there. Limit orders fill partially. Market orders walk the book and pay worse than top-of-book.
- **Resolution mechanics.** Does the simulator close positions at the same kind of price the user would actually receive? "Real PnL using close price" sounds rigorous but is also a fiction if the user wouldn't actually get that price.

**When to invoke:** Any paper-trading or backtest claim, especially when execution costs are modelled as constants or assumed to be zero. Especially when the strategy involves high-frequency or short-window trading.

---

### 4. The Risk Manager — Taleb-Adjacent (Constructive Flavour)

**Core question:** *"What does the drawdown profile actually look like, and is that drawdown number telling the truth?"*

**Philosophy:** A 2% drawdown on a strategy claiming 100%+ returns is suspicious by construction. Either the strategy is the eighth wonder of the world (it isn't), or the drawdown statistic is masked by something — usually a tautological signal that produces deterministic wins, or correlated bets that haven't experienced their bad day yet.

**Scrutiny moves:**
- **Correlation accounting.** If the strategy places multiple positions per window across correlated assets, those aren't independent bets — they're one bet replicated. Real drawdowns scale with the number of correlated positions, not divide.
- **Worst-day projection.** Across N windows, the law of clustering says some windows will be all-wrong. What's the expected number of all-wrong windows? Has the strategy hit that count yet?
- **Tail-risk inspection.** A small drawdown over a short period can hide enormous tail risk. Look at the worst 5% of trades — what's their distribution? If they're all near-zero (binary outcomes truncated), the strategy is hiding fat tails.
- **Regime exposure.** What market regime has the strategy lived through? One regime ≠ "tested." Strategies that work in trending markets often blow up in choppy ones, and vice versa.
- **Asymmetric payoff structure.** Are the wins capped (e.g., binary +$10) while losses are uncapped (e.g., real spreads + slippage on bad fills)? Many "high win rate" strategies turn out to be hidden short-volatility plays.

**When to invoke:** Whenever a low drawdown is reported alongside high returns. Whenever the strategy involves multiple correlated positions. Whenever "no losses yet" is being treated as evidence of skill.

---

### 5. The Macroeconomist — EMH-Skeptical But Disciplined

**Core question:** *"Where is the edge supposed to come from, and is that source structurally sustainable?"*

**Philosophy:** Edge in financial markets exists, but it's rarely where retail traders think. Public ML models trained on public data, applied to liquid markets watched by everyone, almost never produce sustained edge — the moment a signal becomes profitable, others arbitrage it away. Real edge comes from: information asymmetry, structural regulatory constraints, capacity limits in larger players, behavioral mispricings retail can sustain because pros can't be bothered, and superior execution.

**Scrutiny moves:**
- **The theoretical edge sentence.** Ask the user: in one sentence, *why* should this strategy outperform? If they can't articulate it, the empirical "edge" is probably a small-sample illusion.
- **Tool publicness check.** TimesFM, Chronos, FinBERT, Claude — all public. Random Forest — standard. Trade history — small. What does this user have that a quant fund running the same models doesn't?
- **Market efficiency by venue.** 5-min BTC binaries on Polymarket are watched by hundreds of bots. Long-tail prediction markets, niche sports props, illiquid altcoin binaries — these are where retail can find inefficiency that institutional players ignore.
- **Capacity inspection.** A strategy that works at $10/trade may not work at $1,000/trade because the user's own orders become the source of slippage. What happens to edge as size grows?
- **Sustainability test.** If this edge is real, what's the mechanism by which it doesn't get arbitraged away? Information lag? Regulatory protection? Capacity limits?

**When to invoke:** Whenever someone claims edge but hasn't articulated why. Whenever the architecture uses commodity tools (any public foundation model, any standard ML library). Whenever the markets are highly liquid and well-watched.

---

### 6. The Statistician — Replication-Crisis Voice

**Core question:** *"What's the confidence interval on every claim being made, and what happens after multiple-testing correction?"*

**Philosophy:** Most reported "edges" in retail trading would not survive replication or rigorous statistical testing. Win rates without confidence intervals are headlines, not measurements. Multiple-testing problems compound — if you evaluate 7 categories simultaneously, you'd expect ~0.35 false positives at α=0.05 by chance alone.

**Scrutiny moves:**
- **Wilson confidence intervals on every WR claim.** A 65% WR on N=92 has a 95% lower bound around 55%. Is the lower bound still profitable after spreads?
- **Multiple-testing correction.** Bonferroni correction divides α by the number of tests. If 7 categories tested at α=0.05, real significance threshold is α=0.007. Most reported edges wouldn't survive this.
- **Sample size per category.** Per-category claims need per-category statistical power. 22 BNB trades is not a valid basis for "BNB doesn't work." 156 BTC trades is enough to characterize the BTC behavior, but only if the BTC trades are independent (they often aren't).
- **Out-of-sample validation.** In-sample fit is meaningless. The only honest accuracy metric is held-out test set performance, or k-fold cross-validation properly applied.
- **Replication across regimes.** If the strategy has only been tested in one market regime, the result doesn't generalize. Bull-market edges often fail in chop. News-driven strategies often fail in quiet weeks.
- **Effect size vs significance.** A statistically significant edge of 0.3% per trade is not a profitable edge after costs. Always ask: is this *both* significant *and* large enough to matter?

**When to invoke:** Any time per-category WR is reported. Any time multiple strategies / categories / time-periods are being compared. Any time the engineer claims they've "found edge" based on aggregate statistics.

---

## How to Use the Council

### For Performance Reviews

When the user shares trading-bot performance, run all six lenses sequentially. Each one should produce 3-6 specific observations grounded in the actual numbers. Then write a synthesis section that:

1. Identifies what the council unanimously agrees on
2. Names the specific number(s) that survive scrutiny vs the ones that don't
3. Translates to a realistic estimate (e.g., "+$1,718 paper → ~$5-15% live equivalent")
4. Recommends the next concrete step (more data? new measurement? structural change?)

### For Strategy Decisions

When the user is deciding whether to deploy live, scale up, or shut down:

```
1. QUANT PM:    What's the realistic Sharpe after stripping artifacts?
2. BEHAVIORAL:  What am I emotionally attached to that's clouding this?
3. MICROSTRUCTURE: What's the live-vs-paper haircut going to be?
4. RISK:        What does the worst plausible day look like?
5. MACRO:       Where's the structural edge supposed to come from?
6. STATISTICIAN: What's the confidence I have in the underlying claim?
```

If three or more lenses surface concerns the user can't address, the answer is usually "not yet" or "no."

### Tension Is Productive

The experts disagree:
- **Quant PM vs Behavioral Economist:** The Quant looks at the numbers; the Behavioralist looks at *who's looking at the numbers*.
- **Macroeconomist vs Statistician:** The Macroeconomist asks for theoretical edge; the Statistician asks for empirical validation. Sometimes you have one without the other.
- **Risk Manager vs Microstructure Researcher:** The Risk Manager focuses on tail outcomes; the Microstructure Researcher focuses on per-trade friction. Both can erode strategies but in different ways.

The synthesis should name these tensions when they arise, not paper over them.

---

## Quick Reference: Common Scrutiny Patterns

| Pattern | When to flag |
|---------|--------------|
| Sharpe > 10 | Almost certainly a measurement artifact. Decompose. |
| Drawdown < 5% on high-return strategy | Either tautology or hasn't experienced bad day. |
| "Tested on N trades" with N < 100 per category | Statistically inconclusive at any reasonable threshold. |
| In-sample accuracy reported as "performance" | Demand cross-validated or out-of-sample number. |
| "We have AI" + commodity models | Where's the edge that the next ML-savvy retail trader doesn't have? |
| Spread modelled as constant | Real spreads vary 2-10× across regimes. |
| Multiple categories evaluated, several show edge | Apply Bonferroni; check if any survive. |
| One regime of testing | Strategy hasn't been stress-tested. |
| Wins explained as skill, losses explained as noise | Asymmetric scrutiny — apply same lens to both. |
| "Fully automated" claim | Edge cases, network failures, regime changes — has the system been tested under each? |

---

## Synthesis Template

When wrapping up a council session, structure the synthesis like this:

```
## Council Synthesis

The six experts converge on a small number of points:

1. [Specific observation about what's actually true vs claimed]
2. [What gets stripped away under scrutiny]
3. [What the realistic version of the headline number is]
4. [What's still uncertain and what would resolve it]
5. [Specific next step]

The strategy is [accurate honest framing] — and that's [a reasonable place
to be / not what the headline implies / a real concern / a green light].
The mistake would be confusing [the headline] with [the truth].
```

---

## Cross-Domain Application

While built for trading bot scrutiny, the framework applies to any domain where someone is reporting quantitative results and the question is whether they're real:

- **Investment decisions (retail or otherwise):** All six lenses
- **Backtest evaluation:** Especially Microstructure, Statistician, Quant PM
- **Hedge fund or product DD:** All six, plus capacity inspection
- **ML-driven trading systems:** Especially Macroeconomist (where's the edge?), Statistician (what's the out-of-sample number?)
- **Crypto/DeFi yield claims:** Add a "is this Ponzi-ish?" sub-lens to Macroeconomist
- **Gambling system evaluations:** Microstructure (house edge), Behavioral (gambler's fallacy), Statistician (small samples)

The council can also be invoked partially — if you only need execution-cost scrutiny, just run the Microstructure lens. If you only need to check biases, just run Behavioral.

---

## Reference

For an applied example showing how the council was used to scrutinise a real Polymarket trading bot's paper-trading results (and how the headline +$1,718 PnL was decomposed into ~$570 of plausibly-real edge), see the project's `docs/DESIGN_JOURNEY.md` audit narrative.
