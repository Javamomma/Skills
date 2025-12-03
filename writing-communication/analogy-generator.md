---
name: analogy-generator
description: "Creates simple analogies to explain complex technical or legal concepts for non-experts. Use when: (1) User needs to explain technical concept to non-technical audience (clients, juries, executives), (2) User requests 'explain this simply' or 'create an analogy for...', (3) Preparing presentations for non-expert audiences, (4) Legal arguments that need to be accessible to juries, (5) Technical concepts that need executive buy-in, (6) Educational or training materials for beginners."
---

# Analogy Generator

## Overview

Creates clear, relatable analogies to explain complex mining, legal, technical, or financial concepts to non-experts (clients, juries, executives, general public).

## Workflow

### 1. Understand the Concept

Identify:
- **Core mechanism**: How does it actually work?
- **Key relationships**: What affects what?
- **Common misconceptions**: What do people get wrong?
- **Target audience**: Jury? Client? Executive? General public?

### 2. Find Common Ground

Good analogies map technical concepts to:
- Everyday experiences everyone has
- Physical objects people can visualize
- Processes everyone understands
- Relationships everyone knows

**Good domains for analogies**:
- Household items and activities (cooking, plumbing, locks)
- Transportation (cars, traffic, airports)
- Buildings and construction
- Nature and weather
- Human body
- Money and shopping
- Sports and games

### 3. Build the Analogy

#### Structure:

```
[Complex concept] is like [familiar thing].

[Key component A] is like [familiar equivalent A].
[Key component B] is like [familiar equivalent B].

[What happens in complex concept] is similar to [what happens in familiar situation].

Just as [familiar outcome], [complex concept outcome].
```

#### Quality Checks:

✅ **Good analogy**:
- Maps 1:1 (each part of complex concept has clear analog)
- Reveals mechanism or relationship
- Familiar to target audience
- Doesn't require explaining the analogy itself

❌ **Bad analogy**:
- Only superficially similar
- Requires technical knowledge to understand
- Breaks down when extended
- Confuses more than clarifies

### 4. Test and Refine

Ask:
- If someone only understood the analogy, would they grasp the concept?
- Does the analogy reveal WHY, not just WHAT?
- Can the analogy handle follow-up questions?
- Is it memorable?

## Examples

### Example 1: Explain Blockchain (to Executives)

#### Technical Explanation
```
A blockchain is a distributed ledger using cryptographic hashing and consensus
mechanisms to ensure immutability. Each block contains a hash of the previous
block, creating a tamper-evident chain. Nodes reach consensus through proof-of-work
or proof-of-stake algorithms.
```

#### Analogy
```
**Blockchain is like a notebook that multiple people write in, with special rules:**

Imagine 10 accountants keeping track of transactions, but instead of one master
ledger, each accountant has their own identical notebook.

When a new transaction happens:
1. Someone announces it to all 10 accountants
2. Each accountant writes it in their notebook
3. Before writing, each accountant checks: "Do the other 9 notebooks match mine?"
4. If 6 or more notebooks agree on what should be written, everyone writes it

**Why this is secure:**
- **Can't cheat**: To change an old entry, you'd need to change it in 6+ notebooks
  simultaneously without anyone noticing (basically impossible)
- **No single authority**: Even if 2-3 accountants are corrupt, the 7+ honest
  ones keep the record accurate
- **Always available**: If 3 accountants' notebooks are destroyed, the other 7
  still have the complete record

**The "cryptographic hash" is like:**
Each page ending with a unique code (like a fingerprint) that's calculated from
everything written on that page. Change one word, and the fingerprint changes
completely. So everyone can instantly detect if someone tried to alter an old page.

**Limitation of the analogy:**
Real blockchains use complex math (cryptography) instead of accountants literally
reading each other's notebooks. But the principle is the same: agreement among
many independent copies prevents fraud.
```

**Why this works**:
- Notebooks are tangible and understandable
- "6 out of 10 agree" is simple voting logic everyone knows
- Explains WHY it's secure (can't change 6 notebooks secretly)
- Reveals the actual mechanism (distributed consensus)

---

### Example 2: Explain Cable Bolt Ground Support (to Jury)

#### Technical Explanation
```
Cable bolts are tensioned rock reinforcement systems consisting of multi-strand
steel wire rope installed in boreholes and grouted to provide passive support
through frictional resistance and active support through tensioning.
```

#### Analogy
```
**Cable bolts work like big sewing pins holding together layers of fabric:**

Imagine rock above a mining tunnel as layers of heavy fabric (like a thick quilt).
Without support, these layers can separate and fall.

**Cable bolt = Giant safety pin**:
- Drilled hole = where the pin goes through
- Steel cable = the pin itself
- Grout (cement) = glue that holds the pin in place
- Multiple layers of rock = layers of fabric being pinned together

**How it prevents collapse**:
Just like safety pins prevent fabric layers from separating, cable bolts prevent
rock layers from sliding apart. Even if one layer cracks, the bolt holds it
to the stable rock above.

**Why multiple bolts?**:
Same reason you use many pins on a quilt, not just one. Spread the load and
prevent any single point from failing.

**What happens if a cable corrodes?**:
Same as if a safety pin rusts and weakens - it can snap, and the fabric (rock)
separates. That's why we're arguing the mine should have tested for corrosion.

**Limitation**:
Real cable bolts are much stronger than safety pins (supporting hundreds of tons),
but the principle is identical: holding layers together to prevent separation.
```

**Why this works for jury**:
- Everyone has used safety pins or seen quilts
- Visualizes the mechanism (holding layers together)
- Makes "corrosion risk" intuitive (rusted pin breaks)
- Simple enough to remember during deliberation

---

### Example 3: Explain Net Smelter Royalty (to Client)

#### Technical Explanation
```
A net smelter return (NSR) royalty is calculated as a percentage of gross revenue
less allowable deductions for transportation, smelting, refining, and treatment
charges, paid to the mineral rights holder on production from the property.
```

#### Analogy
```
**NSR royalty is like rent on farmland, but only when crops sell:**

Imagine you rent farmland to a farmer. Instead of fixed monthly rent, you agree:
"Pay me 3% of whatever you make when you sell the crops."

**But there are costs between harvest and sale:**
- Farmer harvests wheat
- Pays to truck it to the mill ($50/ton)
- Pays mill to grind it to flour ($80/ton)
- Sells flour for $400/ton

**NSR = Your cut AFTER these processing costs:**

**Gross revenue**: $400/ton (sale price)
**Minus allowable deductions**:
  - Transportation: $50
  - Milling: $80
  Total deductions: $130

**Net Smelter Return**: $400 - $130 = $270/ton

**Your 3% royalty**: 3% × $270 = $8.10/ton

**Why "net" matters**:
If the contract said 3% of "gross" ($400), you'd get $12/ton.
With "net smelter return" ($270), you get $8.10/ton.

The farmer argues: "It's fair because I have to pay those costs to get the
wheat to market. You get 3% of the value after necessary expenses, not including
costs I can't avoid."

**In mining:**
- Wheat = ore (copper, gold, etc.)
- Milling = smelting/refining
- Transportation to mill = transportation to smelter
- Sale price = metal sale price
- Your 3% = the royalty percentage

**Why this matters in your lease:**
Make sure "allowable deductions" are clearly defined. Otherwise, the mining company
might deduct every possible cost and reduce your royalty to nearly nothing.

**Red flag**: If they want to deduct "corporate overhead" or "marketing costs"
- that's like the farmer deducting his office rent and advertising from YOUR
share. Not standard.
```

**Why this works**:
- Farmland rent is familiar concept
- Shows why "net" vs "gross" matters ($$$ difference)
- Reveals potential for abuse (excessive deductions)
- Makes client understand what to negotiate

---

### Example 4: Explain Bayesian Probability Update (to Executives)

#### Technical Explanation
```
Bayes' Theorem updates prior probability P(H) to posterior probability P(H|E)
by incorporating the likelihood ratio P(E|H)/P(E|¬H), where evidence E shifts
belief in hypothesis H proportional to how diagnostic the evidence is.
```

#### Analogy
```
**Bayesian updating is like adjusting a weather forecast as the day goes on:**

**Morning (7am)**: Weather forecast says 60% chance of rain.
This is your "prior" - your starting belief.

**Midday (12pm)**: You look outside and see dark clouds forming.
This is your "evidence."

**Question**: Should you still think it's 60% likely to rain, or update your belief?

**Bayesian thinking says**:
"If it's actually going to rain (hypothesis is true), how likely would I see
dark clouds right now? Very likely - maybe 90%."

"If it's NOT going to rain (hypothesis is false), how likely would I see dark
clouds? Less likely - maybe 20%."

**The clouds are more common when rain is coming (90% vs 20%).**

So seeing clouds should INCREASE your rain probability from 60% to something
higher (maybe 75-80%).

**If you saw bright sun instead:**
- If it will rain: 5% chance of sun right now
- If it won't rain: 80% chance of sun right now

Sun is much more common when rain ISN'T coming. So seeing sun would DECREASE
your probability from 60% to maybe 15%.

**In business/prediction markets:**
- **Prior** (60% rain) = Your starting belief (market price, base rate)
- **Evidence** (clouds/sun) = New information (news, earnings, poll)
- **Updated probability** = Adjusted belief accounting for the evidence

**Key insight:**
Don't just react to news - ask: "Is this news more likely if my hypothesis is
true or false?" Then update your belief proportionally.

**Example**:
- **Prior**: 40% chance the acquisition closes
- **Evidence**: CEO suddenly resigns
- **Question**: Is CEO resignation more likely if deal is closing or if deal
  is falling apart?
  - If deal closing: 10% chance CEO resigns (rare)
  - If deal failing: 60% chance CEO resigns (common - rats leaving ship)

**Conclusion**: Resignation is 6× more likely if deal is failing. Should update
from 40% → maybe 15% chance deal closes.

**That's Bayesian updating.**
```

**Why this works**:
- Everyone understands weather forecasts
- "Is this more likely if X is true or false?" is intuitive
- Shows it's not just reacting to news, but thinking about what news means
- Executives can apply immediately to business decisions

---

### Example 5: Explain Machine Learning (to Jury)

#### Technical Explanation
```
A supervised machine learning model uses labeled training data to learn a function
mapping inputs to outputs by minimizing a loss function through iterative
optimization, then generalizes to make predictions on unseen data.
```

#### Analogy
```
**Machine learning is like teaching a child to identify dogs:**

**Training phase:**

You show the child 1,000 pictures.

For each picture, you say:
- "This is a dog" (500 pictures of dogs)
- "This is not a dog" (500 pictures of cats, cars, trees, etc.)

At first, the child guesses randomly - 50% right, 50% wrong.

After seeing hundreds of examples, the child starts noticing patterns:
- Dogs have four legs
- Dogs have fur
- Dogs have a certain face shape
- Dogs come in many sizes and colors

The child builds an internal "rule" for recognizing dogs, even though you never
explicitly told them the rule. They learned it from examples.

**Testing phase:**

Now you show the child a NEW picture they've never seen before.

The child uses their learned rule: "Four legs, fur, dog-shaped face... this is a dog!"

**Machine learning works exactly the same way:**

1. **Training data** = The 1,000 pictures you showed the child
2. **Learning** = The child noticing patterns and building an internal rule
3. **Model** = The child's internal rule for what makes something a dog
4. **Prediction** = Applying the rule to a new picture

**Why this matters in this case:**

The defendant's algorithm was "trained" on thousands of [specific examples].
It learned patterns and made predictions about [outcome].

**Questions for jury:**
- Was the training data representative? (Did they show pictures of enough different
  breeds, or just golden retrievers?)
- Did they test it properly? (Did they verify the child could identify dogs in
  NEW pictures, or just the ones they trained on?)
- What happens when it's wrong? (If the child calls a wolf a dog, what's the
  consequence?)

**Limitation:**
Real machine learning uses math (statistics and calculus) instead of a child's
brain, but the process is fundamentally the same: learn patterns from examples,
then apply to new cases.
```

**Why this works for jury**:
- Everyone understands teaching a child
- Makes "training data" and "model" concrete
- Reveals potential problems (biased training data)
- Jury can assess reasonableness without understanding math

## Analogy Templates

### Template 1: Process/Mechanism

```
[Complex process] is like [familiar process].

**Steps:**
1. [Technical step 1] is like [familiar step 1]
2. [Technical step 2] is like [familiar step 2]
3. [Technical step 3] is like [familiar step 3]

**Why it works:**
Just as [familiar outcome] happens because [familiar reason],
[technical outcome] happens because [technical reason].

**Limitation:**
The real process uses [technical detail] instead of [simple analog], but the
principle is the same: [core principle].
```

### Template 2: Structure/Architecture

```
[Complex structure] is built like [familiar structure].

**Components:**
- [Component A] acts like [familiar equivalent]
- [Component B] acts like [familiar equivalent]
- [Component C] acts like [familiar equivalent]

**How they work together:**
[Describe interaction using familiar terms]

**What could go wrong:**
If [component] fails, it's like [familiar failure scenario].
```

### Template 3: Relationship/Dependency

```
The relationship between [A] and [B] is like the relationship between
[familiar A] and [familiar B].

When [A] increases, [B] [increases/decreases], just like when [familiar scenario].

**Example:**
[Concrete example using both technical and familiar domains]
```

## Output Format

```markdown
# Analogy: {{Complex Concept}}

## Target Audience
{{Jury / Client / Executive / General Public}}

## Core Concept (Technical)
{{Brief technical explanation}}

## Analogy

{{Main analogy using familiar domain}}

### Key Mappings
- **{{Technical term 1}}** = {{Familiar equivalent 1}}
- **{{Technical term 2}}** = {{Familiar equivalent 2}}
- **{{Technical term 3}}** = {{Familiar equivalent 3}}

### How It Works (Familiar Terms)
{{Explanation using only the analogy}}

### Where the Analogy Breaks Down
{{Honest acknowledgment of limitations}}

**What's simplified:**
{{What the analogy doesn't capture}}

**Still accurate:**
{{Core principle that the analogy correctly represents}}

## Usage Tip
{{When and how to use this analogy effectively}}
```

## Best Practices

- ✅ Use universally familiar domains (food, weather, household, body)
- ✅ Map each key component (1:1 correspondence)
- ✅ Reveal mechanism, not just similarity
- ✅ Acknowledge limitations honestly
- ✅ Test on actual non-expert before using

- ❌ Don't use analogies that require technical knowledge
- ❌ Don't force analogies that don't fit
- ❌ Don't ignore where the analogy breaks down
- ❌ Don't use culturally specific references
- ❌ Don't insult the audience's intelligence ("it's like ELI5")

A great analogy makes the complex feel obvious. If you need to explain the analogy, find a better analogy.
