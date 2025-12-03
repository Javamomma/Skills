---
name: arbitrage-scanner
description: "Identifies arbitrage opportunities and pricing inconsistencies across markets. Use when: (1) User provides odds, prices, or data from multiple markets or sources, (2) User requests arbitrage analysis or asks if prices are consistent, (3) Comparing prediction market prices, betting odds, or financial instrument prices, (4) Looking for 'free lunch' opportunities or mispricings, (5) Analyzing market efficiency, (6) User mentions arbitrage, triangular arbitrage, or price discrepancies."
---

# Arbitrage Scanner

## Overview

Analyzes pricing data across markets to identify arbitrage opportunities (risk-free profit), internal inconsistencies, and mispricings.

## Workflow

### 1. Receive Market Data
User provides:
- **Prices/odds** from multiple sources
- **Market types**: Prediction markets, sports betting, options, currency exchange, etc.
- **Related instruments**: Same underlying, different contracts, or synthetic equivalents

### 2. Identify Arbitrage Type

#### Type 1: Cross-Market Arbitrage
Buy on one market, sell on another.

**Example**: Same outcome priced differently on different platforms.
- Market A: "Yes" at 60¢
- Market B: "No" at 50¢

#### Type 2: Internal Consistency Arbitrage
Related outcomes on same platform violate mathematical laws.

**Example**: Binary market where Yes + No ≠ 100%
- "Yes" priced at 65¢
- "No" priced at 50¢
- Sum = 115¢ (should be 100¢)

#### Type 3: Synthetic Arbitrage
Create equivalent position synthetically for less.

**Example**: Three-way market inconsistency
- Outcome A: 40%
- Outcome B: 35%
- Outcome C: 20%
- Sum = 95% (missing 5%)

#### Type 4: Triangular Arbitrage
Chain of exchanges/conversions that loops back profitably.

**Example**: Currency or crypto triangular arbitrage
- BTC/USD × USD/ETH × ETH/BTC > 1

### 3. Calculate Arbitrage Profit

```markdown
## Arbitrage Opportunity Found

### Market Setup
**Type**: {{Cross-market / Internal / Synthetic}}
**Markets**: {{List sources}}

### Pricing Discrepancy

| Market | Outcome | Price | Implied Probability |
|--------|---------|-------|---------------------|
| {{A}} | {{Yes}} | {{$X}} | {{X%}} |
| {{B}} | {{No}} | {{$Y}} | {{Y%}} |

**Problem**: {{Explain why prices are inconsistent}}

### Arbitrage Strategy

**Position**:
1. {{Buy X on Market A}}
2. {{Buy Y on Market B}}
3. {{Result: guaranteed profit regardless of outcome}}

**Capital Required**: {{$Total}}

**Guaranteed Return**: {{$Profit}} ({{%}} return)

**Breakdown**:

| Scenario | Payout Market A | Payout Market B | Total Payout | Cost | Profit |
|----------|----------------|----------------|--------------|------|--------|
| Outcome 1 | {{$X}} | {{$Y}} | {{$Z}} | {{$C}} | {{$P}} |
| Outcome 2 | {{$X}} | {{$Y}} | {{$Z}} | {{$C}} | {{$P}} |

**In all scenarios**: Profit = {{$P}}
```

## Example Analyses

### Example 1: Binary Market Mispricing

```markdown
## Prediction Market Arbitrage

### Market Data
**Platform A** (Kalshi): "Fed raises rates in Dec" → YES at 72¢
**Platform B** (PredictIt): Same event → NO at 35¢

### Implied Probabilities
- Platform A YES: 72%
- Platform B NO: 35% → implies YES = 65%

**Discrepancy**: 72% vs 65% = 7% gap

### Analysis
If both markets are correct:
- P(Yes) on A = 72%
- P(Yes) on B = 100% - 35% = 65%

This is impossible - same event can't have different probabilities.

### Arbitrage Opportunity

**Strategy**:
- Buy NO on Platform A for 28¢ (since YES is 72¢)
- Buy NO on Platform B for 35¢
- Total cost: 63¢

**Payouts**:
- If YES occurs: Get $0 (lose 63¢) - NO WAIT, this is wrong

Let me recalculate:

**Correct Strategy**:
- Buy YES on Platform B (implied 65¢ value for 65¢) - WAIT

Actually:
- Platform A: YES at 72¢ means NO at 28¢
- Platform B: NO at 35¢

**Arbitrage**:
- Buy NO on Platform A for 28¢
- Buy NO on Platform B for 35¢
- Total: 63¢

If NO wins: Get $1.00 + $1.00 = $2.00, Profit = $2.00 - $0.63 = $1.37 ❌

Let me reconsider. For binary arbitrage:

**Correct Approach**:
- Buy YES on Platform B (costs 65¢, where NO is 35¢)
- Buy NO on Platform A (costs 28¢, where YES is 72¢)
- Total cost: 93¢

**Payouts**:
- If YES: Platform B pays $1.00, Platform A pays $0 = $1.00 total
- If NO: Platform B pays $0, Platform A pays $1.00 = $1.00 total

**Either way**: Get $1.00 back on $0.93 investment = **7¢ profit** (7.5% return)

### Execution Risk
- ⚠️ Transaction fees may eliminate profit
- ⚠️ Withdrawal limits on Platform B (PredictIt: $850)
- ⚠️ Settlement timing differences
- ⚠️ Liquidity - can you fill orders at these prices?
```

### Example 2: Internal Market Consistency

```markdown
## Three-Way Market Inefficiency

### Market Data
**Kalshi Market**: "Which party wins House?"
- Democrats: 48¢
- Republicans: 47¢
- Other: 3¢
- **Total: 98¢**

### Analysis
Sum of probabilities < 100% → guaranteed profit opportunity

**Arbitrage Strategy**:
Buy all three outcomes:
- Democrats: 48¢
- Republicans: 47¢
- Other: 3¢
- **Total cost: 98¢**

**Payout**: Exactly one outcome occurs → get $1.00

**Profit**: $1.00 - $0.98 = **$0.02** (2% return)

### Explanation
When probabilities sum to less than 100%, you can buy all outcomes for less
than the guaranteed payout. This is true arbitrage - zero risk, positive return.

**Why does this happen?**
- Market makers take spread (bid-ask spread)
- Low liquidity on "Other"
- Market inefficiency

**Execution**:
- Low profit margin (2%)
- Need to act quickly (arb will close)
- Consider transaction fees
```

### Example 3: Conditional Market Arbitrage

```markdown
## Conditional Probability Violation

### Market Data
**Market 1**: P(A) = 60%
**Market 2**: P(B) = 40%
**Market 3**: P(A and B) = 30%

### Mathematical Requirement
P(A and B) ≤ min(P(A), P(B))
P(A and B) ≤ min(60%, 40%) = 40% ✅

P(A or B) = P(A) + P(B) - P(A and B)
P(A or B) = 60% + 40% - 30% = 70%

But if Market 4 prices P(A or B) at anything other than 70%, arbitrage exists.

**Market 4**: P(A or B) = 75%

### Arbitrage

**Synthetic Creation of "A or B"**:
- Buy A for 60¢
- Buy B for 40¢
- Sell (A and B) for 30¢ (short it)
- Net cost: 60 + 40 - 30 = 70¢

**Direct Purchase of "A or B"**:
- Buy on Market 4 for 75¢

**Arbitrage**:
- Create synthetic for 70¢
- Sell direct for 75¢
- **Profit: 5¢** (risk-free)
```

### Example 4: Cross-Asset Arbitrage

```markdown
## Triangular Arbitrage (Crypto)

### Market Data
- ETH/USD = $2,000
- BTC/USD = $40,000
- ETH/BTC = 0.048

### Check for Inconsistency

**Direct path**: 1 ETH = $2,000

**Indirect path**:
1. 1 ETH → 0.048 BTC
2. 0.048 BTC → 0.048 × $40,000 = $1,920

**Discrepancy**: $2,000 vs $1,920 = $80 gap

### Arbitrage Strategy

**Starting capital**: $2,000

**Path**:
1. Buy 1 ETH for $2,000
2. Trade 1 ETH → 0.048 BTC
3. Sell 0.048 BTC → $1,920

**Result**: Lost $80 ❌ (This is NOT arbitrage, wrong direction)

**Reverse Path**:
1. Buy 0.048 BTC for $1,920
2. Trade 0.048 BTC → 1 ETH
3. Sell 1 ETH for $2,000

**Result**: **Profit $80** on $1,920 investment (4.2% return) ✅

### Execution Considerations
- ⚠️ Exchange fees (~0.1% each trade = ~$6)
- ⚠️ Slippage on order execution
- ⚠️ Speed (arb closes in seconds)
- ⚠️ Need accounts on all exchanges
- **Net profit after fees**: ~$74 (3.85%)
```

## Arbitrage Quality Assessment

```markdown
## Opportunity Rating

### Size
- **Capital required**: {{$X}}
- **Profit**: {{$Y}}
- **Return**: {{Z%}}
- **Rating**: {{Small / Medium / Large}}

### Risk
- **True arbitrage?**: {{Yes/No - is it guaranteed profit?}}
- **Execution risk**: {{Low/Medium/High}}
  - Liquidity sufficient?
  - Can orders fill at these prices?
  - Timing risk?
- **Counterparty risk**: {{Platform solvency, settlement risk}}
- **Regulatory risk**: {{Legal issues, tax implications}}

### Actionability
- **Speed required**: {{Immediate / Minutes / Hours / Days}}
- **Complexity**: {{Simple / Moderate / Complex}}
- **Barriers**: {{Account requirements, capital requirements, technical barriers}}

### Verdict
**Recommendation**: {{Take / Pass / Investigate Further}}
**Reason**: {{Why or why not}}
```

## False Arbitrage Warnings

### Not Actually Arbitrage

❌ **"Arbitrage" with risk**:
- Different settlement criteria (not truly same outcome)
- Timing differences (one settles before other - path dependency)
- Counterparty risk differences

❌ **Ignoring costs**:
- Transaction fees
- Bid-ask spread
- Withdrawal fees
- Tax implications

❌ **Liquidity illusions**:
- Displayed price not available size
- Can't actually execute at those prices
- Market moves while you're executing

### Example: Fake Arbitrage

```markdown
## Apparent Arbitrage (FALSE)

**Market A**: Team X to win at +200 (bet $100 to win $200)
**Market B**: Team X to lose at -180 (bet $180 to win $100)

**Naive calculation**:
- Bet $100 on win → if wins, profit $200
- Bet $180 on lose → if loses, profit $100
- Total risk: $280

**Outcomes**:
- Team X wins: Win $200, lose $180 = +$20
- Team X loses: Lose $100, win $100 = $0

**Not arbitrage!** One outcome is break-even, need both outcomes profitable.

**Why it fails**: Asymmetric odds don't guarantee profit both ways.
```

## Output Format

```markdown
# Arbitrage Analysis

## Summary
{{Quick verdict: Arbitrage exists / No arbitrage / Unclear}}

## Market Data

| Source | Outcome | Price | Implied Prob | Notes |
|--------|---------|-------|--------------|-------|
| {{A}} | {{X}} | {{$Y}} | {{Z%}} | {{...}} |

## Pricing Consistency Check

**Expected sum of probabilities**: 100%
**Actual sum**: {{X%}}
**Discrepancy**: {{Difference}}

## Arbitrage Opportunity

{{If exists}}:

### Strategy
1. {{Action 1}}
2. {{Action 2}}
3. {{Action 3}}

### Capital Required
{{$Amount}}

### Guaranteed Profit
{{$Amount}} ({{%}} return)

### Payout Table
{{Show all scenarios}}

### Quality Assessment
{{Rating and risks}}

### Recommendation
{{Take / Pass / Investigate}} because {{reason}}

{{If not exists}}:
**No arbitrage opportunity**. Market prices are internally consistent.

## Sensitivity Analysis
{{How much would prices need to move for arbitrage to appear?}}
```

## Best Practices

- ✅ Verify same underlying event/outcome (not just similar)
- ✅ Account for all fees and costs
- ✅ Check liquidity at displayed prices
- ✅ Consider settlement timing and criteria
- ✅ Assess execution speed requirements
- ✅ Identify why arbitrage exists (who's wrong?)
- ✅ Calculate all scenarios, not just favorable ones

- ❌ Don't assume displayed price = fillable price
- ❌ Don't ignore counterparty risk
- ❌ Don't forget about taxes
- ❌ Don't call something arbitrage if any scenario loses money

True arbitrage is rare and fleeting. Most "arbitrage" opportunities are either false, too small after costs, or compensating for real but hidden risks.
