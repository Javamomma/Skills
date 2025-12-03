---
name: pre-mortem-facilitator
description: "Conducts pre-mortem analysis to identify failure modes before launching projects. Use when: (1) User is about to start a project, trade, investment, or major decision, (2) User requests 'pre-mortem', 'what could go wrong', or 'failure analysis', (3) Planning phase of any significant undertaking, (4) Before committing capital or resources, (5) User wants to stress-test a plan or strategy, (6) Risk assessment for business decisions."
---

# Pre-Mortem Facilitator

## Overview

Conducts structured pre-mortem analysis by having you imagine a project has failed 6 months in the future, then work backwards to identify the most likely causes and preventive measures.

## Workflow

### 1. Establish the Scenario

```markdown
## Pre-Mortem Setup

**Project/Decision**: {{Name}}
**Timeline**: {{When launched / When decision made}}
**Key Objectives**: {{What success looks like}}
**Stakeholders**: {{Who is involved/affected}}
**Capital/Resources at Risk**: {{$Amount or resource commitment}}
```

### 2. Set the Future Failure Point

```markdown
## Imagining Failure

**Date**: {{6 months from now / appropriate timeframe}}

**Scenario**: It is now {{DATE}}. The project has failed catastrophically.

- The {{project/trade/investment}} is shut down / abandoned / lost money
- {{Specific failure outcome - be vivid and specific}}
- You're conducting a post-mortem asking: "What went wrong?"

**Your task**: Describe the chain of events that led to this failure.
```

### 3. Elicit Failure Modes

Ask structured questions:

#### Category 1: Execution Failures
```
Q1: What internal mistakes did you/your team make?
- Did you misjudge your own capabilities?
- Did scope creep kill the project?
- Did you run out of time/money?
- Did team conflict derail progress?

Q2: What did you build/do that you shouldn't have?
- Wrong features? Wrong market? Wrong timing?

Q3: What didn't you build/do that you should have?
- Missing critical functionality?
- Insufficient testing?
- Inadequate preparation?
```

#### Category 2: Market/External Failures
```
Q4: How did the market/environment change?
- Competitor action?
- Regulatory change?
- Economic shift?
- Technology disruption?

Q5: What assumptions about the world turned out to be wrong?
- Market size?
- Customer willingness to pay?
- Adoption timeline?
```

#### Category 3: Hidden Risk Realizations
```
Q6: What risk did you know about but underestimate?
- "We knew it was possible but thought it was unlikely"

Q7: What risk did you not even consider?
- "We never thought that could happen"
- "That was our blind spot"
```

#### Category 4: Second-Order Effects
```
Q8: What unintended consequences occurred?
- You solved problem A but created problem B?
- Success in one area caused failure elsewhere?

Q9: What happened BECAUSE you did this project?
- Opportunity cost - what didn't get done?
- Resource drain from other priorities?
- Reputational damage?
```

### 4. Generate Failure Narratives

```markdown
## Failure Scenario #{{N}}: {{Descriptive Name}}

**Likelihood**: {{High / Medium / Low}}
**Impact**: {{Catastrophic / Severe / Moderate}}
**Priority**: {{Likelihood × Impact}}

### The Story
{{Narrative: How this failure unfolded, step by step}}

It started when {{initial event/decision}}.

Then, {{consequence 1}} happened because {{reason}}.

This led to {{consequence 2}}, which we didn't anticipate.

By the time we realized {{critical insight}}, it was too late because {{reason}}.

The project failed when {{final straw}}.

### Root Causes
1. {{Fundamental reason 1}}
2. {{Fundamental reason 2}}
3. {{Fundamental reason 3}}

### Warning Signs We Should Have Seen
- {{Early indicator 1}}
- {{Early indicator 2}}
- {{Early indicator 3}}

### Prevention Strategy
**What we should do NOW**:
1. {{Specific action to prevent this failure}}
2. {{Specific action to detect early}}
3. {{Contingency plan if it starts happening}}

**Decision point**: {{What metric/signal triggers aborting?}}
```

## Example Pre-Mortem

### Example: Mining Acquisition

```markdown
## Pre-Mortem: Copper Mine Acquisition

### Project Overview
- **Decision**: Acquire idle copper mine in Nevada for $15M
- **Plan**: Restart operations, reach production in 18 months
- **Expected return**: $8M/year EBITDA
- **Date**: December 2024

### Failure Scenario (June 2025)

**It is now June 2025. The acquisition has been a disaster.**

You've spent $22M (vs. planned $15M acquisition + $5M restart = $20M).
Mine still not producing. Board is demanding you shut it down.
Your CEO role is in jeopardy.

**What went wrong?**

---

## Failure Mode 1: Permitting Hell

**Likelihood**: HIGH
**Impact**: CATASTROPHIC
**Priority**: 🔴 CRITICAL

### The Story

We closed the acquisition in January 2025, confident that restarting operations
would be straightforward since it was a previously permitted mine.

What we didn't realize: The old permit had expired, and EPA regulations had
changed significantly. The mine's historic discharge permit was no longer
compliant with new Clean Water Act standards.

By March, when we submitted the permit renewal, EPA flagged 12 deficiencies.
Each required expensive engineering studies. Timeline: 18-24 months just for
the permit.

We tried to argue the grandfather clause applied, but our own lawyers said we
had weak grounds because the mine had been idle for 5+ years.

By June, we've spent $7M on the acquisition, $3M on consultants and engineering
studies, and we're not even close to permitted. Carrying costs (maintenance,
property taxes, legal) are $200K/month.

Board pulls the plug. Mine is re-listed for sale (we'll get maybe $8M).

**Total loss: $9M + opportunity cost**

### Root Causes
1. **Due diligence failure**: Didn't verify current permit status, assumed "permitted mine" = "ready to operate"
2. **Regulatory assumption**: Didn't anticipate post-2020 regulatory changes
3. **Timeline optimism**: Assumed 6-month permit renewal; should have assumed 24+ months

### Warning Signs
- Seller was eager to close quickly (red flag - why?)
- Seller's disclosure was vague on "regulatory compliance status"
- No recent correspondence with EPA in the data room

### Prevention Strategy

**NOW**:
1. ✅ Hire environmental attorney to review EXACT current permit status
2. ✅ Request copy of EPA correspondence from last 5 years
3. ✅ Get opinion letter: "Can we operate under existing permits or not?"
4. ✅ Model 24-month permitting timeline into acquisition pro forma

**During DD**:
- Schedule call with EPA regional office
- Review state water quality standards changes since 2019
- Identify ALL required permits (air, water, waste, blasting, etc.)

**Decision point**: If permit renewal required, walk away unless seller reduces price by $5M

---

## Failure Mode 2: Hidden Geotechnical Disaster

**Likelihood**: MEDIUM
**Impact**: CATASTROPHIC
**Priority**: 🟡 HIGH

### The Story

Mine was shut down because copper prices crashed in 2020. What we didn't know:
it was ALSO shut down because of an unstable pit wall.

Previous owner did NOT disclose that the north wall had shown signs of movement.
They just quietly shut down and blamed economics.

We discovered this in April 2025 when our geotechnical engineer did a survey
and found 15cm of movement over the past 3 years. The wall is actively failing.

Options:
1. Reinforce wall: $12M, 18-month project
2. Mine around it: Lose 40% of reserves
3. Accept risk: Massive liability exposure

None are economically viable. Mine is worthless.

### Root Causes
1. **Inadequate technical DD**: Accepted seller's geotech reports without independent verification
2. **Assumed economic shutdown**: Didn't question why mine closed when copper was still $3.50/lb
3. **No current site assessment**: Should have commissioned our own geotech survey

### Warning Signs
- Seller provided 2019 geotech report but not 2020 (year of closure)
- Mine closed "due to economics" but copper prices were still decent
- Unusual indemnity language in purchase agreement re: "site conditions"

### Prevention Strategy

**NOW**:
1. ✅ Hire independent geotechnical engineer for full site assessment
2. ✅ Request ALL engineering reports from 2018-present (not just what seller provides)
3. ✅ Interview the mine manager who was there when it closed (if possible)
4. ✅ Add $3M contingency for "unknown site conditions"

**During DD**:
- Review daily production logs for anomalies before closure
- Look for sudden shutdowns or restricted areas
- Check for insurance claims related to ground stability

**Decision point**: No deal without clean geotech report from OUR engineer

---

## Failure Mode 3: Copper Price Collapse

**Likelihood**: MEDIUM
**Impact**: SEVERE
**Priority**: 🟡 HIGH

### The Story

We modeled the mine at $4.00/lb copper (current price).

In March 2025, China's economy crashed. Demand for copper plummeted.
Price dropped to $2.80/lb.

At $2.80/lb, the mine's operating cost of $2.60/lb leaves only $0.20/lb margin.
With sustaining capex, it's cash flow negative.

We can't justify restart capital when the mine would lose money. Project shelved.

### Root Causes
1. **Price assumption**: Modeled single-point estimate ($4.00) not range
2. **No stress test**: Didn't analyze viability at $3.00, $2.50
3. **Market timing**: Bought at cycle peak without considering mean reversion

### Warning Signs
- Copper at 10-year highs when we bid
- China stimulus fading
- Inventory builds at LME

### Prevention Strategy

**NOW**:
1. ✅ Model economics at $3.50, $3.00, $2.50/lb copper
2. ✅ Require IRR > 15% even at $3.00/lb
3. ✅ Structure deal with earn-out tied to copper price (seller shares downside)
4. ✅ Hedge first 2 years of production at $3.75/lb

**Decision point**: Walk away if uneconomic below $3.00/lb copper

---

## Summary: Risk Matrix

| Failure Mode | Likelihood | Impact | Preventable? | Action Priority |
|--------------|------------|--------|--------------|-----------------|
| Permitting disaster | High | Catastrophic | YES | 🔴 Do NOW |
| Geotech surprise | Medium | Catastrophic | YES | 🔴 Do NOW |
| Price collapse | Medium | Severe | PARTIAL | 🟡 Hedge |
| Water scarcity | Low | Severe | YES | 🟢 Verify in DD |
| Labor shortage | Medium | Moderate | PARTIAL | 🟢 Contingency plan |
| Community opposition | Low | Moderate | YES | 🟢 Stakeholder engagement |

## Pre-Mortem Conclusion

**Recommendation**: PAUSE acquisition

**Required actions before proceeding**:
1. Independent permit status verification (2 weeks)
2. Independent geotech assessment (4 weeks)
3. Copper price stress test and hedging strategy (1 week)

**Go/No-Go criteria**:
- ✅ Permits valid and renewable within 6 months
- ✅ Clean geotech report
- ✅ Mine economically viable at $3.00/lb copper
- ✅ Can hedge 50% of first 2 years production

**If any criterion fails**: Renegotiate price or walk away

**Value of this pre-mortem**: Identified $9M+ potential loss scenarios that weren't in our initial risk assessment.
```

## Output Format

```markdown
# Pre-Mortem Analysis: {{Project Name}}

## Setup
- **Project**: {{description}}
- **Timeline**: {{dates}}
- **Investment**: {{$amount or resources}}
- **Success criteria**: {{what we're trying to achieve}}

## Future Failure Scenario
{{Vivid description of what failure looks like 6 months out}}

## Failure Modes (Ranked by Priority)

### 1. {{Failure Name}}
**Likelihood**: {{H/M/L}}
**Impact**: {{Catastrophic/Severe/Moderate}}

**The Story**: {{Narrative of how this unfolds}}

**Root Causes**:
{{Fundamental reasons}}

**Warning Signs**:
{{What we should watch for}}

**Prevention**:
{{What to do NOW to prevent or mitigate}}

**Kill criteria**:
{{When to abandon project if this starts happening}}

[Repeat for each major failure mode]

## Risk Matrix
{{Table summarizing all failure modes}}

## Recommended Actions

### Before Proceeding
{{Must-do items}}

### Go/No-Go Criteria
{{Specific conditions that must be met}}

### If We Proceed
{{Monitoring plan, contingencies, kill criteria}}

## Conclusion
{{Overall recommendation: Proceed / Pause / Abandon}}
{{Reasoning}}
{{Value of pre-mortem: what we learned}}
```

## Facilitation Tips

### Creating Psychological Safety
- Frame as "imagine it failed" not "assume you'll fail"
- Emphasize: "Our goal is to PREVENT these failures, not predict them"
- Reward pessimism: "Great, what else could go wrong?"

### Eliciting Hidden Concerns
- "What are you worried about but haven't mentioned?"
- "What would the pessimist on your team say?"
- "If you were betting against this, how would you bet?"

### Avoiding Groupthink
- Ask each person to write failure scenarios independently first
- Explicitly invite disagreement with base plan
- Reward identification of unconsidered risks

### When to Stop
- ✅ Identified top 5-10 failure modes
- ✅ Covered execution, market, hidden, and second-order risks
- ✅ Have concrete prevention actions for each
- ✅ Team agrees on go/no-go criteria

Don't make pre-mortem too exhaustive. Goal is to surface critical risks, not enumerate every possible bad thing. Focus on scenarios that are both plausible and preventable.
