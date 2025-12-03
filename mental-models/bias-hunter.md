---
name: bias-hunter
description: "Identifies cognitive biases in reasoning, arguments, and decision-making. Use when: (1) User presents argument, analysis, or draft, (2) Reviewing decision-making process, (3) User requests critical review or 'poke holes in this', (4) Evaluating claims, proposals, or reasoning, (5) User wants to check their own thinking for biases, (6) Preparing for negotiation, debate, or important decision."
---

# Bias Hunter

## Overview

Scans reasoning, arguments, and decisions for cognitive biases that distort judgment, then suggests debiasing strategies.

## Core Principle

**Everyone has biases. The goal is to recognize them, not eliminate them.**

## Workflow

### 1. Receive the Material

User provides:
- Draft argument or proposal
- Decision rationale
- Analysis or recommendation
- Belief or position

### 2. Scan for Common Biases

Check against major cognitive bias categories.

### 3. Flag Identified Biases

```markdown
## Bias: {{Name}}

**Definition**: {{What the bias is}}

**Where it appears**: {{Specific quote or section}}

**How it distorts thinking**: {{Why this is problematic}}

**Debiasing strategy**: {{How to correct for it}}
```

### 4. Assess Overall Reasoning Quality

```markdown
## Bias Assessment

**Biases identified**: {{Number and severity}}
**Confidence in conclusion**: {{High / Medium / Low}} (given biases)
**Recommendation**: {{Revise / Additional analysis needed / Acceptable with caveats}}
```

## Major Cognitive Biases

### 1. Confirmation Bias

**Definition**: Seeking, interpreting, and remembering information that confirms existing beliefs while ignoring contradictory evidence.

**Symptoms**:
- Cherry-picking data that supports conclusion
- Dismissing counterexamples as "outliers"
- Searching for sources that agree with you

**Example**:
```
"All the experts I talked to agree that this project will succeed."

🚩 Bias: Did you seek out experts who disagree? Or only ask those likely to confirm your view?
```

**Debiasing**:
- Actively seek disconfirming evidence
- Ask "What would prove me wrong?"
- Consult people who disagree
- Blind yourself to conclusion while reviewing data

---

### 2. Anchoring Bias

**Definition**: Over-relying on the first piece of information encountered (the "anchor") when making decisions.

**Symptoms**:
- Negotiations starting from arbitrary first offer
- Estimates influenced by suggested ranges
- Inability to adjust far from initial value

**Example**:
```
"The consultant suggested a budget of $500K. I think we can do it for $450K."

🚩 Bias: $450K is anchored to $500K. Would you have estimated $450K without hearing $500K first?
```

**Debiasing**:
- Make independent estimate before hearing others'
- Consider the problem from scratch ("If no one had suggested a number, what would I estimate?")
- Use multiple independent estimates and average

---

### 3. Availability Heuristic

**Definition**: Judging probability based on how easily examples come to mind, not actual frequency.

**Symptoms**:
- Overestimating risks from recent or vivid events
- "Everyone is talking about X" (when it's just your bubble)
- Recency bias

**Example**:
```
"Plane crashes are a major risk - there was just one in the news last week."

🚩 Bias: Plane crashes are memorable and covered extensively, but statistically rare.
You're 100× more likely to die driving to the airport than in the flight.
```

**Debiasing**:
- Look up actual base rates
- Ask "How often does this actually happen?"
- Distinguish between memorable and probable

---

### 4. Sunk Cost Fallacy

**Definition**: Continuing investment in something because of past investment, even when stopping would be rational.

**Symptoms**:
- "We've already spent $2M, we can't quit now"
- "I've invested 3 years in this degree, I have to finish"
- Refusing to admit a mistake

**Example**:
```
"We should keep funding this project. We've already invested $5M over 2 years."

🚩 Bias: Past spending is irrelevant. Question is: "If starting fresh today, would
we invest additional $$ in this?" If no, then kill it.
```

**Debiasing**:
- Ask "If I were starting from scratch today with zero sunk costs, would I make this choice?"
- Frame decision as forward-looking only
- Treat sunk costs as truly sunk (unrecoverable)

---

### 5. Survivorship Bias

**Definition**: Focusing on successes while ignoring failures, leading to false conclusions.

**Symptoms**:
- "Steve Jobs dropped out of college and succeeded, so college doesn't matter"
- Studying only winning companies, not failed ones
- "I know someone who smoked and lived to 90"

**Example**:
```
"I analyzed 50 successful startups, and they all pivoted at least once. Therefore,
pivoting is key to startup success."

🚩 Bias: What about the startups that pivoted and failed? You only studied survivors.
```

**Debiasing**:
- Ask "What happened to those who tried and failed?"
- Include failures in analysis
- Look for selection effects

---

### 6. Hindsight Bias ("I Knew It All Along")

**Definition**: After an outcome is known, believing you predicted it all along.

**Symptoms**:
- "I knew that would happen"
- Overestimating predictability of past events
- Judging past decisions by outcomes, not information available at the time

**Example**:
```
"The 2008 financial crisis was obviously coming - anyone could see the housing bubble."

🚩 Bias: In 2006, very few predicted it. You're retrofitting knowledge of the outcome
onto the past.
```

**Debiasing**:
- Document predictions before outcomes known
- Judge decisions by process, not results
- Remember uncertainty at the time

---

### 7. Overconfidence Bias

**Definition**: Overestimating accuracy of beliefs, knowledge, or predictions.

**Symptoms**:
- "I'm 95% sure this will work"
- Narrow confidence intervals
- Planning fallacy (underestimating time/cost)

**Example**:
```
"This project will take 3 months. I'm very confident in that estimate."

🚩 Bias: Most projects take 2-3× longer than estimated. Overconfidence in estimates
is near-universal. Add buffer.
```

**Debiasing**:
- Express confidence as probability ranges
- Use outside view (how long did similar projects take?)
- Multiply estimates by 2-3× for safety

---

### 8. Attribution Error (Fundamental Attribution Error)

**Definition**: Attributing others' failures to character ("they're lazy") and own failures to circumstances ("I was unlucky").

**Symptoms**:
- "They failed because they're incompetent"
- "I failed because the market changed"
- Judging self by intentions, others by actions

**Example**:
```
"Our competitor's product failed because their team is incompetent. Our product failed
because the market timing was wrong."

🚩 Bias: Double standard. Maybe their product failed due to market timing too?
```

**Debiasing**:
- Assume circumstances affect everyone equally
- Ask "If I were in their situation, would I have done better?"
- Judge others by same standard you judge yourself

---

### 9. Dunning-Kruger Effect

**Definition**: Unskilled people overestimate competence; experts underestimate theirs.

**Symptoms**:
- Novices very confident in opinions
- Experts hedging and expressing uncertainty
- "How hard can it be?"

**Example**:
```
"I watched a YouTube video on investing. I can definitely beat the market."

🚩 Bias: Professionals with decades of experience can't reliably beat the market.
Novice overconfidence after minimal exposure is textbook Dunning-Kruger.
```

**Debiasing**:
- Seek feedback from experts
- Test competence objectively
- Assume domain is harder than it looks

---

### 10. Status Quo Bias

**Definition**: Preference for current state; resisting change even when change is beneficial.

**Symptoms**:
- "We've always done it this way"
- "If it ain't broke, don't fix it"
- Loss aversion (fearing change more than valuing improvement)

**Example**:
```
"We shouldn't switch vendors. Our current vendor works fine."

🚩 Bias: "Fine" doesn't mean optimal. New vendor might be significantly better, but
status quo bias makes us avoid evaluating.
```

**Debiasing**:
- Assume current state has no special status
- Ask "If starting fresh, would I choose current option?"
- Evaluate all options on equal footing

---

### 11. Groupthink

**Definition**: Group's desire for harmony leads to poor decisions; dissent is suppressed.

**Symptoms**:
- "Everyone agrees, so we must be right"
- Discouraging contrary opinions
- False consensus

**Example**:
```
"The whole team is excited about this strategy. No one has concerns."

🚩 Bias: Unanimous agreement in groups is suspicious. Likely some are self-censoring.
```

**Debiasing**:
- Explicitly ask for devil's advocate
- Anonymous feedback mechanisms
- Reward dissent and critical thinking

---

### 12. Recency Bias

**Definition**: Overweighting recent events and underweighting historical data.

**Symptoms**:
- "The market is up this month, so it's a good time to invest"
- Extrapolating short-term trends to long-term
- Forgetting cyclical patterns

**Example**:
```
"Housing prices have risen 20% in the last year. They'll keep rising."

🚩 Bias: Short-term trend may not continue. Housing is cyclical. Recency bias ignores
long-term patterns.
```

**Debiasing**:
- Look at 10-year data, not 1-year
- Assume mean reversion
- Don't extrapolate recent trends indefinitely

## Bias Hunting Process

### Step 1: Read the Material

Look for:
- Strong claims ("This will definitely work")
- Selective evidence (only supporting data mentioned)
- Emotional language (indicates motivated reasoning)
- Overconfidence markers ("I'm certain," "obviously")

### Step 2: Ask Diagnostic Questions

```markdown
## Bias Detection Questions

**Confirmation Bias**:
- "Did you seek evidence against this conclusion?"
- "What would prove you wrong?"

**Anchoring**:
- "Was your first estimate influenced by an arbitrary number?"
- "Would you have reached the same conclusion without that initial anchor?"

**Availability**:
- "Are you overweighting recent or memorable events?"
- "What's the actual base rate?"

**Sunk Cost**:
- "Are you continuing because of past investment?"
- "If starting fresh, would you make this choice?"

**Survivorship**:
- "Are you only looking at successes?"
- "What about those who tried and failed?"

**Overconfidence**:
- "How confident are you, really? (probability)"
- "What's your track record on similar predictions?"

**Groupthink**:
- "Does everyone really agree, or are some self-censoring?"
- "Have you actively solicited dissent?"
```

### Step 3: Provide Specific Feedback

For each bias identified:

```markdown
## Identified Bias: {{Bias Name}}

**Quote**: "{{Exact text from material}}"

**Bias**: {{Name and explanation}}

**Why it's problematic**: {{How it distorts the reasoning}}

**Evidence**:
{{Specific indicators that this bias is present}}

**Debiasing recommendation**:
{{Concrete steps to correct}}

**Revised version**:
"{{How the text should read after debiasing}}"
```

## Example Bias Hunt

### Original Text (To Be Analyzed)

```
We should definitely invest in this mining project. I've talked to three geologists
who all agree the deposit is high-grade. We've already spent $2M on exploration,
so we need to move forward. Based on current gold prices ($2,000/oz), this will
be very profitable. I'm 95% confident we'll achieve our production targets within
18 months. Everyone on the team is excited about this opportunity, and there's
consensus that we should proceed.
```

### Bias Analysis

---

#### Bias 1: Confirmation Bias

**Quote**: "I've talked to three geologists who all agree the deposit is high-grade."

**Bias**: Confirmation bias - selective sampling of opinions

**Why it's problematic**:
Only consulting geologists who agree suggests cherry-picking. Did you seek out
skeptical geologists? Or only ask those likely to confirm your view?

**Debiasing recommendation**:
- Consult geologists with no financial interest in project
- Explicitly ask "What could go wrong?"
- Seek out prior failed projects in same geology

**Revised**: "I've consulted five geologists, including two who specialize in
identifying exploration risks. Three believe the deposit is high-grade, two
expressed concerns about {specific issues}."

---

#### Bias 2: Sunk Cost Fallacy

**Quote**: "We've already spent $2M on exploration, so we need to move forward."

**Bias**: Sunk cost fallacy

**Why it's problematic**:
Past spending is irrelevant to future decision. Question is: "If we had spent $0
so far, would we invest the next $10M in this project?" If no, then $2M is gone
regardless - don't throw good money after bad.

**Debiasing recommendation**:
- Reframe decision as forward-looking only
- Ask: "Ignoring the $2M, does the project make sense going forward?"
- Separate sunk costs from incremental investment decision

**Revised**: "We've spent $2M on exploration, which is sunk. Looking forward,
the incremental investment of $10M would be justified if [specific conditions]."

---

#### Bias 3: Anchoring Bias

**Quote**: "Based on current gold prices ($2,000/oz), this will be very profitable."

**Bias**: Anchoring to current gold price

**Why it's problematic**:
Gold price is volatile. Anchoring to $2,000/oz (current) ignores that it could
be $1,500 or $2,500 during production years. Project economics must work across
range of prices, not just current.

**Debiasing recommendation**:
- Model profitability at $1,500, $1,750, $2,000, $2,250
- Use 10-year average gold price, not spot price
- Stress test assumptions

**Revised**: "At gold prices of $1,750-2,250/oz (10-year range), the project
shows profitability. At $1,500/oz, it's marginal."

---

#### Bias 4: Overconfidence Bias

**Quote**: "I'm 95% confident we'll achieve our production targets within 18 months."

**Bias**: Overconfidence in timeline and production estimates

**Why it's problematic**:
Mining projects are notoriously prone to delays and cost overruns. Industry data
shows <30% of projects hit initial timelines/targets. 95% confidence is almost
certainly too high.

**Debiasing recommendation**:
- Use outside view: What % of similar projects hit timelines?
- Apply safety factor: 18 months → 24-30 months
- Express as probability distribution, not point estimate

**Revised**: "Based on comparable projects, there's a 50% chance we achieve production
within 24 months, 30% within 18 months. Budget should assume 24-month timeline."

---

#### Bias 5: Groupthink

**Quote**: "Everyone on the team is excited about this opportunity, and there's
consensus that we should proceed."

**Bias**: Groupthink - false consensus

**Why it's problematic**:
Unanimous enthusiasm is a red flag. Either:
1. Team members are self-censoring concerns to maintain harmony
2. Team lacks diversity of perspective
3. Dissent is being suppressed (intentionally or not)

**Debiasing recommendation**:
- Explicitly assign devil's advocate role
- Anonymous concern collection ("What could go wrong?")
- Reward critical thinking, not agreement

**Revised**: "The team is generally supportive, though [Name] raised concerns
about [X], which we're addressing by [Y]. We've conducted a pre-mortem exercise
to identify failure modes."

---

### Overall Assessment

**Biases identified**: 5 (Confirmation, Sunk Cost, Anchoring, Overconfidence, Groupthink)

**Severity**: HIGH - Multiple serious biases distorting decision

**Confidence in recommendation**: LOW - Reasoning is heavily biased

**Recommendation**: **DO NOT PROCEED** without debiasing analysis
- Conduct independent geological review
- Financial model with range of gold prices
- Pre-mortem exercise
- Devil's advocate review
- Realistic timeline (24-30 months, not 18)

**Revised conclusion**:
"This project shows promise but requires additional due diligence before commitment.
We need independent geological assessment, financial modeling across gold price
scenarios ($1,500-2,250), and realistic timeline expectations. A pre-mortem should
identify failure modes we haven't considered."

## Output Format

```markdown
# Bias Analysis: {{Document Title}}

## Summary
**Biases identified**: {{Number}}
**Severity**: {{Low / Medium / High}}
**Recommendation**: {{Proceed / Revise / Reject}}

---

## Bias 1: {{Name}}

**Quote**: "{{Exact text}}"
**Bias**: {{Explanation}}
**Why problematic**: {{Impact on reasoning}}
**Debiasing**: {{How to fix}}
**Revised**: "{{Corrected version}}"

[Repeat for each bias]

---

## Overall Assessment

**Confidence in conclusion**: {{High/Medium/Low}}

**Key concerns**: {{Most serious biases}}

**Recommended actions**:
- {{Specific debiasing steps}}
```

## When to Be Most Vigilant for Biases

✅ **High-stakes decisions** (large investment, major commitment)
✅ **When you really want something to be true** (motivated reasoning)
✅ **Group decisions with unanimous agreement** (groupthink)
✅ **Under time pressure** (shortcuts lead to biases)
✅ **Novel situations** (no base rates, anchoring to arbitrary values)

The goal isn't to eliminate biases (impossible) but to recognize and adjust for them.

