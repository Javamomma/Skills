---
name: bayesian-updater
description: "Applies Bayes' Theorem to update probabilities based on new evidence. Use when: (1) User provides base probability and new evidence, (2) User requests 'update probability' or 'Bayesian analysis', (3) Evaluating how new information changes likelihood of outcomes, (4) Working with prediction markets, forecasting, or probabilistic reasoning, (5) User mentions prior probability, posterior probability, or likelihood ratios, (6) Assessing impact of news or data on beliefs."
---

# Bayesian Updater

## Overview

Applies Bayes' Theorem to calculate updated (posterior) probabilities when new evidence emerges, showing clear mathematical reasoning and intuitive explanations.

## Workflow

### 1. Gather Inputs

Required information:
- **Prior probability P(H)**: Initial belief before new evidence (e.g., "30% chance of X")
- **New evidence E**: What you just learned (e.g., "Poll shows Y")
- **Likelihood P(E|H)**: Probability of seeing this evidence if hypothesis is true
- **Likelihood P(E|¬H)**: Probability of seeing this evidence if hypothesis is false

### 2. Apply Bayes' Theorem

**Formula**:
```
P(H|E) = [P(E|H) × P(H)] / P(E)

Where:
P(E) = P(E|H) × P(H) + P(E|¬H) × P(¬H)
```

**In words**:
```
Posterior = (Likelihood of evidence given hypothesis × Prior) / (Total probability of evidence)
```

### 3. Calculate Step-by-Step

Show all work:

```markdown
## Bayesian Update

### Given Information
- **Hypothesis (H)**: {{State the hypothesis clearly}}
- **Prior P(H)**: {{X%}} - {{explain why this is the starting point}}
- **Evidence (E)**: {{Describe what we observed}}
- **P(E|H)**: {{Y%}} - {{probability of evidence if H is true}}
- **P(E|¬H)**: {{Z%}} - {{probability of evidence if H is false}}

### Calculations

**Step 1: Calculate P(¬H)**
P(¬H) = 1 - P(H) = 1 - {{X%}} = {{result}}

**Step 2: Calculate P(E) - Total Probability of Evidence**
P(E) = P(E|H) × P(H) + P(E|¬H) × P(¬H)
P(E) = ({{Y%}} × {{X%}}) + ({{Z%}} × {{complement}})
P(E) = {{calculation}}

**Step 3: Apply Bayes' Theorem**
P(H|E) = [P(E|H) × P(H)] / P(E)
P(H|E) = [({{Y%}} × {{X%}})] / {{P(E)}}
P(H|E) = {{result}}

### Result
**Posterior Probability**: {{Final %}}

**Change**: {{Original prior}} → {{New posterior}} ({{direction and magnitude}})
```

### 4. Provide Intuitive Explanation

```markdown
## What This Means

**Before the evidence**: We thought there was a {{prior}}% chance.

**The evidence {{supports/undermines}} the hypothesis because**:
{{Explain the likelihood ratio - why evidence is more/less likely under hypothesis}}

**After incorporating the evidence**: Our belief should be {{posterior}}%.

**Strength of update**:
- {{Small/Moderate/Large}} update
- Evidence was {{weak/moderate/strong}}
- {{Direction: increased confidence / decreased confidence / minimal change}}
```

## Likelihood Ratio Analysis

```markdown
## Likelihood Ratio

LR = P(E|H) / P(E|¬H) = {{Y%}} / {{Z%}} = {{ratio}}

**Interpretation**:
- LR > 1: Evidence supports hypothesis ({{ratio}}× more likely if true)
- LR = 1: Evidence is neutral (equally likely either way)
- LR < 1: Evidence undermines hypothesis ({{ratio}}× less likely if true)

**In this case**: The evidence is {{X times}} more likely if {{H/¬H}}, which
{{strongly/moderately/weakly}} {{supports/undermines}} the hypothesis.
```

## Example Applications

### Example 1: Prediction Market Update

```markdown
## Market Outcome Probability Update

### Scenario
You're trading on Kalshi market: "Will S&P 500 close above 4500 on Dec 31?"

**Prior**: Market price is 65¢ (implies 65% probability)
**Evidence**: Fed announces surprise rate cut
**Question**: What should the new probability be?

### Likelihood Estimation

**P(E|H)** - Probability of rate cut if S&P will close above 4500:
- Rate cuts generally bullish for stocks
- If market is strong (will hit 4500), Fed less likely to cut aggressively
- Estimate: 40% (somewhat likely, but not highly probable)

**P(E|¬H)** - Probability of rate cut if S&P will NOT reach 4500:
- If market weak, Fed more likely to cut rates
- Rate cuts typically happen in weaker economic conditions
- Estimate: 70% (quite likely)

### Calculation

P(H) = 0.65 (prior market price)
P(¬H) = 0.35

P(E) = (0.40 × 0.65) + (0.70 × 0.35)
P(E) = 0.26 + 0.245 = 0.505

P(H|E) = (0.40 × 0.65) / 0.505
P(H|E) = 0.26 / 0.505 = 0.515 = 51.5%

### Result
**New probability: 51.5%** (down from 65%)

**Interpretation**: Rate cut is actually BEARISH signal here because it's more
likely to happen if the economy/market is weak. Market is likely overpriced at 65¢.

**Trading signal**: Consider selling or betting NO.
```

### Example 2: Legal Case Outcome

```markdown
## Case Settlement Probability

### Scenario
Your client is defendant in environmental lawsuit.

**Prior**: Based on similar cases, 70% chance plaintiff wins
**Evidence**: Key expert witness for plaintiff withdraws
**Question**: Updated win probability for plaintiff?

### Likelihood Estimation

**P(E|H)** - Probability expert withdraws if plaintiff will win:
- If case is strong, expert less likely to bail
- Estimate: 10%

**P(E|¬H)** - Probability expert withdraws if plaintiff will lose:
- If case weak, expert may see writing on wall and leave
- Estimate: 60%

### Calculation

P(H) = 0.70
P(E) = (0.10 × 0.70) + (0.60 × 0.30) = 0.07 + 0.18 = 0.25
P(H|E) = (0.10 × 0.70) / 0.25 = 0.28 = 28%

### Result
**New probability plaintiff wins: 28%** (down from 70%)

**Interpretation**: Expert withdrawal is strong evidence of weak case.
Likelihood ratio = 0.10/0.60 = 0.167 (evidence is 6× more likely if plaintiff
will lose).

**Recommendation**: Reassess settlement offers. Defense position much stronger.
```

### Example 3: Due Diligence Red Flag

```markdown
## Acquisition Risk Assessment

### Scenario
Evaluating potential mine acquisition.

**Prior**: 15% chance of hidden environmental liabilities based on sector average
**Evidence**: Seller refuses to provide complete historical drilling logs
**Question**: Updated risk probability?

### Likelihood Estimation

**P(E|H)** - Probability of refusal if liabilities exist:
- If hiding something, very likely to refuse disclosure
- Estimate: 80%

**P(E|¬H)** - Probability of refusal if no liabilities:
- Maybe just disorganized or protective of IP
- Estimate: 20%

### Calculation

P(H) = 0.15
P(E) = (0.80 × 0.15) + (0.20 × 0.85) = 0.12 + 0.17 = 0.29
P(H|E) = (0.80 × 0.15) / 0.29 = 0.414 = 41.4%

### Result
**New probability of hidden liabilities: 41.4%** (up from 15%)

**Interpretation**: Document refusal is strong red flag. Likelihood ratio = 4,
meaning this behavior is 4× more likely if liabilities exist.

**Recommendation**: Either require full disclosure or adjust bid price down
significantly to account for 41% risk.
```

## Multiple Evidence Updates

When you have sequential evidence:

```markdown
## Sequential Bayesian Updates

**Starting Prior**: P₀(H) = {{initial}}

**Evidence 1**: {{E₁}}
→ P₁(H|E₁) = {{calculate}}

**Evidence 2**: {{E₂}}
→ P₂(H|E₁,E₂) = {{calculate using P₁ as new prior}}

**Evidence 3**: {{E₃}}
→ P₃(H|E₁,E₂,E₃) = {{calculate using P₂ as new prior}}

**Final Probability**: {{P₃}}

**Cumulative Change**: {{P₀}} → {{P₃}} ({{magnitude and direction}})
```

### Example: Sequential Market Updates

```
Prior: 50% (no information)

Evidence 1: Insider sells shares → LR = 0.7 → 41% (bearish)
Evidence 2: Earnings beat estimates → LR = 2.5 → 67% (bullish)
Evidence 3: CEO resigns → LR = 0.5 → 50% (bearish)

Final: Back to 50% after three pieces of conflicting evidence
```

## Common Estimation Challenges

### When Likelihoods Are Unclear

If you can't quantify P(E|H) precisely:

1. **Use ranges**:
   - Conservative estimate: {{low}}
   - Best guess: {{middle}}
   - Optimistic estimate: {{high}}
   - Calculate posterior for each

2. **Relative assessment**:
   - Is evidence more likely if H is true or false?
   - How much more likely? (2×? 10×? 100×?)
   - This gives you likelihood ratio directly

3. **Reference class**:
   - Find similar situations
   - Use base rates from those cases

### Sensitivity Analysis

```markdown
## Sensitivity Analysis

Testing how posterior changes with different likelihood assumptions:

| P(E\|H) | P(E\|¬H) | LR | Posterior |
|---------|----------|-----|-----------|
| 0.30 | 0.70 | 0.43 | {{calc}} |
| 0.50 | 0.70 | 0.71 | {{calc}} |
| 0.70 | 0.70 | 1.00 | {{calc}} |
| 0.90 | 0.70 | 1.29 | {{calc}} |

**Conclusion**: Posterior is {{robust/sensitive}} to likelihood assumptions.
Even under {{pessimistic/optimistic}} assumptions, probability remains {{range}}.
```

## Output Format

```markdown
# Bayesian Probability Update

## Scenario
{{Clear statement of hypothesis and evidence}}

## Prior Belief
**P(H)**: {{X%}}
**Basis**: {{Why this is reasonable starting point}}

## New Evidence
**E**: {{What was observed}}

## Likelihood Assessment

### If Hypothesis is TRUE
**P(E|H)**: {{Y%}}
**Reasoning**: {{Why evidence would have this probability if H is true}}

### If Hypothesis is FALSE
**P(E|¬H)**: {{Z%}}
**Reasoning**: {{Why evidence would have this probability if H is false}}

## Calculation

[Show all steps]

## Updated Belief
**P(H|E)**: {{Result%}}

**Change**: {{Prior}} → {{Posterior}} ({{±X%}} change)

## Interpretation
{{Plain English explanation of what this means}}

## Likelihood Ratio
{{LR value and interpretation}}

## Confidence in Update
- Strength of evidence: {{Weak/Moderate/Strong}}
- Confidence in likelihoods: {{Low/Medium/High}}
- Robustness: {{Result robust to assumption changes?}}

## Action Implications
{{What should you do differently based on this update?}}
```

## Best Practices

- ✅ Always state hypothesis clearly
- ✅ Show all calculation steps
- ✅ Explain likelihood assessments (don't just state numbers)
- ✅ Provide intuitive interpretation
- ✅ Acknowledge uncertainty in estimates
- ✅ Consider sensitivity to assumptions
- ✅ Relate posterior to practical decisions

## Common Mistakes to Avoid

- ❌ Confusing P(E|H) with P(H|E) (prosecutor's fallacy)
- ❌ Ignoring base rates (using 50% prior when evidence suggests otherwise)
- ❌ Double counting evidence
- ❌ Using motivated reasoning to inflate/deflate likelihoods
- ❌ Forgetting to update from new posterior for sequential evidence

Update probabilities honestly based on what evidence actually tells you, not what you want to hear.
