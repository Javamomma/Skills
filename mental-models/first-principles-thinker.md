---
name: first-principles-thinker
description: "Breaks problems down to fundamental truths instead of reasoning by analogy. Use when: (1) User faces complex problem or decision, (2) User requests 'think from first principles' or fundamental analysis, (3) Challenging assumptions or conventional wisdom, (4) Novel problems without clear precedents, (5) User wants to question 'the way things are done', (6) Innovation or creative problem-solving needed."
---

# First Principles Thinker

## Overview

Deconstructs problems into fundamental truths and builds solutions from the ground up, rather than reasoning by analogy or copying what others do.

## Core Principle

**"What is absolutely true? What must be true? Build from there."**

## Workflow

### 1. Identify the Problem Statement

```markdown
## Problem
{{State the problem clearly}}

**Current approach** (reasoning by analogy):
"We do it this way because [industry standard / competitors / tradition / best practice]"
```

### 2. Challenge Every Assumption

Ask: "Is this actually true, or just what we assume?"

```markdown
## Assumptions to Challenge

**Assumption 1**: {{Common belief}}
- **Why do we believe this?** {{Source of belief}}
- **Is it fundamentally true?** {{Test it}}
- **What if it's wrong?** {{Implications}}

**Assumption 2**: {{Another belief}}
[Repeat]
```

### 3. Break Down to Fundamental Truths

Ask: "What do we know to be absolutely true?"

```markdown
## Fundamental Truths

**Truth 1**: {{Physics / Math / Human nature / Economic law}}
**Truth 2**: {{Another undeniable fact}}
**Truth 3**: {{Core constraint that cannot be avoided}}

These are the foundation. Everything else is derivative.
```

### 4. Rebuild from First Principles

```markdown
## First Principles Reasoning

**Given Truth 1** ({{fundamental truth}}):
→ This means we must {{logical consequence}}

**Given Truth 2** ({{fundamental truth}}):
→ This means we could {{alternative approach}}

**Combining Truths 1 + 2**:
→ The optimal solution is {{novel approach built from fundamentals}}

**This contradicts conventional wisdom that says** {{what everyone else does}}.
**But conventional wisdom is based on** {{flawed assumption we identified}}.
```

### 5. Compare to Conventional Approach

```markdown
## Comparison

| Approach | Conventional (Analogy) | First Principles |
|----------|------------------------|------------------|
| Reasoning | "This is how it's done" | "This is what must be true" |
| Solution | {{Standard approach}} | {{Novel approach}} |
| Constraint | {{Assumed limit}} | {{Actual limit}} |
| Cost/Benefit | {{Outcome}} | {{Better outcome}} |
```

## Example Analyses

### Example 1: SpaceX Rocket Cost (Classic First Principles)

**Problem**: Rockets are prohibitively expensive ($65M+ per launch).

#### Conventional Reasoning (Analogy)
```
"Rockets have always been expensive. All aerospace companies charge $60M+ per launch.
Therefore, rockets must inherently cost that much."

→ Conclusion: Space travel will always be expensive.
```

#### First Principles Reasoning

**Challenge the assumption**:
- Is the rocket itself expensive, or just the way we build/buy rockets?

**Break down to fundamentals**:
```
## Fundamental Truths

**Truth 1**: A rocket is made of materials (aluminum, titanium, carbon fiber, fuel)
**Truth 2**: Material costs are known and relatively cheap
**Truth 3**: Laws of physics determine how much fuel/thrust is needed

## Material Cost Analysis

**Falcon 9 rocket**:
- Aluminum alloy: $X per kg
- Titanium components: $Y per kg
- Carbon fiber: $Z per kg
- Fuel (RP-1 + LOX): $200,000 per launch
- Electronics: $A

**Total raw material cost: ~$2M**

## The Gap

**Market price**: $65M
**Raw materials**: $2M
**Gap**: $63M

**That gap is**: manufacturing process, labor, profit, institutional overhead, R&D amortization
```

**First principles conclusion**:
```
"If we can manufacture rockets more efficiently and reuse them, we can reduce
cost to a fraction of current prices. The laws of physics don't require $65M;
human processes do."

→ SpaceX solution: Vertical integration (build in-house), reusability, optimized
   manufacturing → Reduced launch cost to $15M-30M
```

---

### Example 2: Electric Car Batteries (Tesla)

**Problem**: Electric cars are too expensive because batteries cost too much.

#### Conventional Reasoning
```
"Battery packs cost $600/kWh. Therefore, a 60 kWh battery costs $36,000.
This makes electric cars unaffordable."

→ Conclusion: Wait for battery technology breakthrough.
```

#### First Principles Reasoning

**Challenge assumption**:
- Why do battery packs cost $600/kWh?
- What are batteries made of?

**Break down to fundamentals**:
```
## Material Composition

**Lithium-ion battery cell contents**:
- Lithium: $X per kg
- Cobalt: $Y per kg
- Nickel: $Z per kg
- Aluminum (casing): $A per kg
- Carbon (anode): $B per kg

**Raw material cost**: ~$80/kWh (not $600!)

## The Gap

**Market price**: $600/kWh
**Raw materials**: $80/kWh
**Gap**: $520/kWh (6.5× markup!)

**That gap is**: Cell manufacturing, pack assembly, BMS (battery management system),
safety systems, profit
```

**First principles conclusion**:
```
"If we build a massive factory optimized for battery production (Gigafactory),
we can approach material costs more closely. No law of physics says batteries
must cost $600/kWh."

→ Tesla solution: Gigafactory → Reduced cost to $150/kWh → Made EVs affordable
```

---

### Example 3: University Education Cost

**Problem**: College tuition is $60,000/year and students graduate with $100K debt.

#### Conventional Reasoning
```
"College has always been expensive. Top universities charge $60K+. Therefore,
quality education must cost this much."

→ Conclusion: Accept debt or don't go.
```

#### First Principles Reasoning

**Challenge assumption**:
- What is education fundamentally?
- What creates learning?

**Break down to fundamentals**:
```
## Fundamental Truths

**Truth 1**: Learning requires information transfer from expert to student
**Truth 2**: Information can be transmitted via: lecture, book, video, practice, discussion
**Truth 3**: Mastery requires practice and feedback
**Truth 4**: Credentials signal competence to employers

## Cost Analysis

**What students pay for at $60K/year**:
- Instruction: ~$10K (professors' salaries divided by students)
- Facilities: ~$8K (buildings, labs, gyms)
- Administration: ~$15K (bloated bureaucracy)
- Research subsidy: ~$7K (student tuition subsidizes research)
- Brand/network: ~$20K (prestige, alumni connections)

**What's actually required for learning**:
- Information access: $0 (internet, libraries, free courseware)
- Practice opportunities: $0-1K (online labs, projects)
- Feedback: $1-5K (instructor time)
- Assessment: $500 (testing, evaluation)
- Credential: ??? (this is where it gets interesting)
```

**First principles conclusion**:
```
"The information and instruction can be delivered for ~$2-5K/year. The remaining
$55K is institutional overhead and credential signaling. We're not paying for
education; we're paying for the diploma."

**Implication**:
- Self-education + credential alternatives (certifications, portfolio, bootcamps) can
  achieve same outcome for 10% of cost
- Online universities (WGU, Georgia Tech OMSCS) offer same credential for $7K total

→ First principles approach: Question whether traditional 4-year residential model
   is necessary, or if alternative paths achieve the same goal (employable skills)
```

---

### Example 4: Office Real Estate

**Problem**: Our company pays $1M/year for downtown office space.

#### Conventional Reasoning
```
"Successful companies have impressive downtown offices. Our competitors lease
Grade-A space. Therefore, we need expensive office space to attract talent and
impress clients."
```

#### First Principles Reasoning

**Challenge assumption**:
- Why do we have an office?
- What functions does it serve?

**Break down to fundamentals**:
```
## Fundamental Truths

**Truth 1**: Work requires tools, space, and collaboration
**Truth 2**: Knowledge work can be done anywhere with internet
**Truth 3**: Some collaboration benefits from in-person interaction
**Truth 4**: Employees value commute time and flexibility

## Functions of Office

**Original office purposes**:
1. **Access to equipment** (computers, servers, printers)
   - First principles: Computers are now portable, servers are cloud, printing rare
   - **Required?** NO

2. **Centralized collaboration**
   - First principles: Video calls enable real-time collaboration, async tools enable
     async collaboration
   - **Required?** Partially (some in-person beneficial, not daily)

3. **Supervision/management**
   - First principles: Output-based management works remotely
   - **Required?** NO (this is trust issue, not technical requirement)

4. **Client impressions**
   - First principles: Do clients care about our office or our results?
   - **Required?** Minimal (meet at client site or co-working space as needed)

## Cost-Benefit

**Office**: $1M/year + employee commute time (2hr/day × 50 employees × $50/hr
value) = $1M + $1.3M (lost productivity) = **$2.3M total cost**

**Remote + occasional co-working**: $50K/year for co-working day passes when needed
**Savings**: $2.25M/year
```

**First principles conclusion**:
```
"The office exists because 'that's how companies work,' not because it's fundamentally
necessary. Offices solved 1990s problems (access to equipment, centralized information).
Those problems no longer exist."

→ First principles approach: Default remote, rent conference space as needed, save $2M/year
```

## First Principles vs. Reasoning by Analogy

| Method | Reasoning by Analogy | First Principles |
|--------|---------------------|------------------|
| **Starting point** | "How do others do it?" | "What is fundamentally true?" |
| **Logic** | "X works for them, so it will work for us" | "Given truths A+B, solution C follows" |
| **Innovation** | Incremental (copy and tweak) | Breakthrough (novel solutions) |
| **Risk** | Lower (proven path) | Higher (unproven path) |
| **Outcome** | Competitive (same as others) | Potentially dominant (different approach) |
| **When to use** | Uncertainty is high, stakes are low | High stakes, ability to test fundamentals |

## Process Template

```markdown
# First Principles Analysis: {{Problem}}

## Step 1: State the Conventional Approach
"The standard way to {{problem}} is {{conventional solution}} because {{reasoning}}."

## Step 2: Identify Hidden Assumptions
**Assumption 1**: {{Belief taken as given}}
- **Source**: {{Why do we believe this?}}
- **Evidence**: {{Is this actually proven, or just tradition?}}

## Step 3: Break Down to Fundamentals
**What is absolutely, physically, mathematically, or logically true?**

**Fundamental Truth 1**: {{Undeniable fact}}
**Fundamental Truth 2**: {{Another undeniable fact}}
**Fundamental Truth 3**: {{Core constraint}}

## Step 4: Build Up from Fundamentals
**Given Truth 1**: → This means {{logical implication}}
**Given Truth 2**: → This means {{another implication}}
**Combining truths**: → Therefore, {{novel solution}}

## Step 5: Compare to Convention
**Conventional**: {{Standard approach and its cost/constraints}}
**First Principles**: {{New approach and its advantages}}
**Difference**: {{Why first principles is better, or what trade-offs exist}}

## Step 6: Test the Reasoning
**What could invalidate this?**
- {{Potential flaw 1}}
- {{Potential flaw 2}}

**How can we test?**
- {{Experiment or pilot to validate}}
```

## When First Principles Thinking Works Best

✅ **Use first principles when**:
- Industry is ripe for disruption (lots of assumptions, little innovation)
- Stakes are high (big cost savings or competitive advantage possible)
- You have ability to test (can run experiments to validate reasoning)
- Conventional wisdom is clearly suboptimal
- Novel problems with no precedent

❌ **Don't use first principles when**:
- Established solutions work well (don't reinvent the wheel)
- Cost of being wrong is catastrophic (medicine, aviation - stick to proven)
- You lack domain knowledge to identify true fundamentals
- Time constraints require fast decision (analogy is faster)

## Common Pitfalls

### ❌ Mistaking Opinions for Fundamentals
```
Bad: "People fundamentally want X"
Better: "In experiments, 70% of people chose X over Y when offered both"
```

### ❌ Ignoring Hidden Costs
```
Bad: "Batteries cost $80 in materials, so we can make them for $80"
Better: "Materials are $80, but manufacturing, QC, safety systems add $70"
```

### ❌ Overconfidence in Novel Solutions
```
Bad: "Everyone else is doing it wrong; my first principles approach is obviously better"
Better: "First principles suggests X might work; we should test it before scaling"
```

## Output Format

```markdown
# First Principles Analysis: {{Problem}}

## Conventional Approach
{{How it's normally done and why}}

## Hidden Assumptions
{{What we're taking for granted}}

## Fundamental Truths
{{What is absolutely, undeniably true}}

## First Principles Solution
{{What follows logically from the fundamentals}}

## Comparison
{{Conventional vs. First Principles - costs, benefits, trade-offs}}

## Validation Plan
{{How to test if the first principles reasoning is correct}}
```

First principles thinking is a tool for breaking free from conventional wisdom when conventional wisdom is suboptimal. It's not always right, but it's how breakthroughs happen.
