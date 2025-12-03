---
name: pareto-optimizer
description: "Applies 80/20 rule to identify high-leverage tasks and eliminate low-value work. Use when: (1) User has long to-do list or feels overwhelmed, (2) Prioritization challenges, (3) User requests help focusing on 'what matters most', (4) Time management or productivity optimization, (5) Resource allocation decisions, (6) User wants to do less but achieve more."
---

# Pareto Optimizer

## Overview

Applies the Pareto Principle (80/20 rule) to identify the 20% of tasks that produce 80% of results, helping focus effort on high-leverage activities.

## Core Principle

**The Pareto Principle**: 80% of outcomes come from 20% of inputs.

**Examples**:
- 80% of sales from 20% of customers
- 80% of bugs from 20% of code
- 80% of value from 20% of features
- 80% of results from 20% of effort

## Workflow

### 1. List All Tasks/Activities

```markdown
## Current Task List

1. {{Task 1}}
2. {{Task 2}}
3. {{Task 3}}
...
{{N}}. {{Task N}}

**Total tasks**: {{N}}
```

### 2. Score Each Task

Rate on two dimensions:

**Impact** (1-10): How much does this move the needle toward your goal?
**Effort** (1-10): How much time/energy does this require?

```markdown
## Task Scoring

| Task | Impact (1-10) | Effort (1-10) | Impact/Effort Ratio |
|------|---------------|---------------|---------------------|
| {{Task 1}} | {{X}} | {{Y}} | {{X/Y}} |
| {{Task 2}} | {{X}} | {{Y}} | {{X/Y}} |
...
```

### 3. Calculate Impact/Effort Ratio

**High-leverage tasks**: High impact, low effort (Quick wins)
**Critical tasks**: High impact, high effort (Major projects)
**Low-leverage tasks**: Low impact, low effort (Busy work)
**Time sinks**: Low impact, high effort (Avoid!)

### 4. Create Prioritization Matrix

```
        High Impact
            |
    [Critical] | [High-Leverage]
    --------+----------
    [Time Sink]| [Low-Leverage]
            |
        Low Impact
     Low Effort    High Effort
```

### 5. Apply 80/20 Rule

Identify the top 20% of tasks (by impact):

```markdown
## Top 20% (High-Leverage Tasks)

**These {{N}} tasks will produce 80% of your results:**

1. {{Task X}} - Impact: {{score}}, Effort: {{score}}, Ratio: {{X}}
2. {{Task Y}} - Impact: {{score}}, Effort: {{score}}, Ratio: {{X}}
...

**Action**: Do these FIRST. Ruthlessly protect time for these.
```

### 6. Handle the Bottom 80%

```markdown
## Bottom 80% (Low-Leverage Tasks)

**These {{N}} tasks produce only 20% of results:**

### Delegate
{{Tasks someone else can do}}

### Delete
{{Tasks that actually don't need doing}}

### Defer
{{Tasks that can wait until high-priority items done}}

### Simplify
{{Tasks you can do faster/easier}}
```

## Example Optimizations

### Example 1: Startup Founder To-Do List

#### Original Task List (15 items)

```markdown
1. Finish product roadmap Q1
2. Review 30 customer support tickets
3. Update company blog
4. Interview 5 candidates for developer role
5. Attend networking lunch
6. Respond to 50 emails
7. Create investor update deck
8. Fix bug in checkout flow (revenue-blocking)
9. Post on social media
10. Review marketing analytics
11. Call top 3 customers for feedback
12. Organize team meeting
13. Clean up Slack channels
14. Optimize AWS costs
15. Read industry news
```

#### Task Scoring

| Task | Impact | Effort | Ratio | Category |
|------|--------|--------|-------|----------|
| 8. Fix checkout bug | 10 | 2 | 5.0 | 🔥 High-Leverage |
| 11. Call top customers | 9 | 2 | 4.5 | 🔥 High-Leverage |
| 7. Investor update | 8 | 3 | 2.7 | ⚡ Critical |
| 1. Product roadmap | 9 | 6 | 1.5 | ⚡ Critical |
| 4. Interview candidates | 8 | 5 | 1.6 | ⚡ Critical |
| 14. Optimize AWS costs | 4 | 6 | 0.7 | 🗑️ Time Sink |
| 10. Review analytics | 5 | 2 | 2.5 | 📋 Low-Leverage |
| 5. Networking lunch | 3 | 3 | 1.0 | 📋 Low-Leverage |
| 6. Respond to emails | 4 | 4 | 1.0 | 📋 Low-Leverage |
| 12. Team meeting | 3 | 2 | 1.5 | 📋 Low-Leverage |
| 2. Support tickets | 2 | 4 | 0.5 | 🗑️ Time Sink |
| 3. Update blog | 2 | 3 | 0.7 | 🗑️ Time Sink |
| 9. Social media | 2 | 1 | 2.0 | 📋 Low-Leverage |
| 13. Clean Slack | 1 | 2 | 0.5 | 🗑️ Time Sink |
| 15. Read news | 1 | 1 | 1.0 | 📋 Low-Leverage |

#### 80/20 Analysis

**Top 20% (3 of 15 tasks = 20%)**:

1. ✅ **Fix checkout bug** (Impact: 10, Effort: 2)
   - **Why top 20%**: Revenue-blocking, affects all customers, quick fix
   - **Action**: Do THIS MORNING

2. ✅ **Call top 3 customers** (Impact: 9, Effort: 2)
   - **Why top 20%**: Direct product feedback, relationship building, identifies next features
   - **Action**: Schedule today, 30 min each

3. ✅ **Investor update deck** (Impact: 8, Effort: 3)
   - **Why top 20%**: Maintains investor confidence, required for next funding round
   - **Action**: 90 minutes this afternoon

**These 3 tasks (7 hours total) will produce 80% of value.**

---

#### Bottom 80% - Action Plan

**Critical but time-consuming (do, but schedule strategically)**:
- Product roadmap → Block Friday afternoon, 4 hours
- Interview candidates → Delegate initial screen to CTO, you do final round only

**Delegate**:
- Customer support tickets → Hire contractor or assign to team member
- Blog update → Marketing intern
- Social media → Marketing intern with approval workflow
- Review analytics → Weekly summary from marketing lead, not manual review

**Delete** (don't actually need doing):
- Networking lunch → Skip unless specific high-value contact
- Clean Slack channels → Not important, delete from list
- Read industry news → Skim headlines only, 10 min max

**Defer** (wait until high-priority done):
- AWS optimization → Next month (not urgent, cost difference is $200/mo)
- Team meeting → Async update via email instead

**Simplify**:
- Respond to emails → Batch process, use templates, aim for <30 min/day
  - Only respond to emails from: customers, investors, key candidates
  - Auto-archive rest

---

#### Optimized Task List (6 items)

**Monday Morning**:
1. Fix checkout bug (2 hours) → DONE by 11 AM
2. Call 3 customers (1.5 hours) → DONE by 1 PM
3. Investor deck (1.5 hours) → DONE by 3 PM

**Result**: 80% of value delivered by 3 PM on Monday.

**Rest of week**:
4. Product roadmap (Friday, 4 hours)
5. Final round interviews (3×1 hour, scheduled)
6. Email batching (30 min/day)

**Eliminated**: 9 tasks (60% of original list) via delegate/delete/defer/simplify

---

### Example 2: Personal Productivity

#### Original List (20 tasks)

```
1. Finish quarterly report (work)
2. Gym workout
3. Respond to 15 work emails
4. Buy groceries
5. Call mom
6. Clean garage
7. Research vacation destinations
8. Prepare client presentation (work)
9. File taxes
10. Read book chapter
11. Organize photos
12. Fix leaky faucet
13. Learn Spanish on Duolingo
14. Update resume
15. Meal prep for week
16. Catch up on TV shows
17. Return Amazon packages
18. Deep clean kitchen
19. Review investment portfolio
20. Plan son's birthday party
```

#### 80/20 Analysis

**Top 20% (4 of 20 tasks):**

1. ✅ **File taxes** (Impact: 10, Effort: 3)
   - **Why**: Deadline approaching, legal requirement, $1000s at stake
   - **Action**: Saturday morning, 3 hours

2. ✅ **Client presentation** (Impact: 10, Effort: 4)
   - **Why**: $50K contract depends on this, career-critical
   - **Action**: Tonight, 2 hours

3. ✅ **Quarterly report** (Impact: 8, Effort: 3)
   - **Why**: Performance review input, affects promotion/raise
   - **Action**: Thursday at work, 3 hours

4. ✅ **Plan son's birthday** (Impact: 9, Effort: 2)
   - **Why**: Family priority, deadline (this weekend), high emotional value
   - **Action**: Tonight, 1 hour

**These 4 tasks (11 hours) address highest-stakes items.**

---

**Bottom 80% - Action Plan:**

**Delegate/Outsource**:
- Groceries → Instacart delivery
- Meal prep → Pre-made meals or meal kit service
- Garage cleaning → Hire TaskRabbit, $100
- Leaky faucet → Plumber, $150
- Deep clean kitchen → Cleaning service

**Delete** (not actually important):
- Catch up on TV shows → Entertainment, not priority
- Research vacation → Can wait until after taxes/presentation done
- Organize photos → "Someday/maybe" list
- Duolingo → Nice to have, not critical
- Update resume → Not job hunting, defer

**Batch/Simplify**:
- Work emails → 15 min batch, twice daily
- Return packages → Combine with grocery trip
- Portfolio review → Quarterly only, not now

**Quick wins** (<15 min each):
- Call mom → 10 min call while walking
- Buy groceries → 30 min Instacart order

---

#### Optimized List (7 items)

**This week's focus**:
1. File taxes (Saturday AM)
2. Client presentation (tonight)
3. Quarterly report (Thursday)
4. Birthday party planning (tonight)
5. Groceries (Instacart, 20 min)
6. Call mom (10 min)
7. Email batching (15 min, 2×/day)

**Outsourced**: 5 tasks ($250 total cost for ~8 hours saved = $31/hour value)
**Deleted**: 5 tasks (recognize they're not priorities right now)
**Deferred**: 3 tasks (move to next month)

**Result**: 80% of value with 35% of original tasks.

---

## Pareto Analysis Framework

```markdown
# Pareto Optimization: {{Context}}

## Original Task List
{{List all tasks}}

**Total**: {{N}} tasks

---

## Task Scoring

| Task | Impact (1-10) | Effort (1-10) | Ratio | Category |
|------|---------------|---------------|-------|----------|
| {{}} | {{}} | {{}} | {{}} | {{}} |

---

## 80/20 Breakdown

### Top 20% (High-Leverage)
**These {{N}} tasks produce 80% of results:**

1. {{Task}} - {{Why this matters most}}
2. {{Task}} - {{Why this matters}}

**Total time**: {{X hours}}
**Expected value**: 80% of outcomes

---

### Bottom 80% - Action Plan

#### Delegate
{{Tasks + to whom + cost if applicable}}

#### Delete
{{Tasks you're dropping entirely}}

#### Defer
{{Tasks moving to later}}

#### Simplify
{{Tasks you'll do faster/easier}}

---

## Optimized Task List

**Focus on these {{N}} tasks:**

1. {{Priority 1}} - {{When}}
2. {{Priority 2}} - {{When}}

**Result**: {{X%}} of value with {{Y%}} of tasks

**Time saved**: {{Z hours/week}}
**How to use saved time**: {{Reinvest in high-leverage activities or rest}}
```

## Key Questions for Pareto Analysis

1. **"If I could only do ONE task today, which would have the biggest impact?"**
   - That's your #1 priority

2. **"Which tasks would still matter in a year?"**
   - Long-term thinking filters out noise

3. **"What would happen if I didn't do this at all?"**
   - If answer is "nothing," delete it

4. **"Can someone else do this for less than my time is worth?"**
   - If yes, delegate or outsource

5. **"Am I doing this because it matters or because it's easy?"**
   - Easy ≠ important

## Common 80/20 Patterns

### Business

- **Customers**: 80% of revenue from 20% of customers
  - **Action**: Focus retention/expansion on top 20%

- **Products**: 80% of profit from 20% of products
  - **Action**: Double down on winners, cut losers

- **Features**: 80% of value from 20% of features
  - **Action**: Perfect core features before adding more

- **Effort**: 80% of results from 20% of activities
  - **Action**: Identify which activities matter, cut rest

### Personal

- **Relationships**: 80% of fulfillment from 20% of relationships
  - **Action**: Invest in deep friendships, not broad network

- **Possessions**: 80% of use from 20% of possessions
  - **Action**: Declutter the 80% you don't use

- **Skills**: 80% of outcomes from 20% of skills
  - **Action**: Master high-leverage skills deeply

## Warnings

### ❌ Don't Ignore the 80%

The bottom 80% might include:
- Necessary but low-leverage tasks (hygiene, admin)
- Maintenance work (prevents decay)
- Long-term investments (compound slowly)

**Solution**: Delegate/automate these, don't delete all.

### ❌ Don't Assume 80/20 is Exact

It's a heuristic, not a law. Might be 70/30, 90/10, or 95/5.

**Point**: Imbalance between inputs and outputs is common. Some activities are far more valuable than others.

### ❌ Don't Neglect Balance

Optimizing for pure output ignores:
- Rest and recovery
- Relationships
- Health
- Fun

**Solution**: Apply Pareto to each life domain separately, not just work.

## Output Format

```markdown
# Pareto Analysis Results

## Original Workload
- **Total tasks**: {{N}}
- **Estimated time**: {{X hours}}

## Top 20% (High-Leverage)
**{{N}} tasks → 80% of value**

1. {{Task}} (Impact: {{X}}, Effort: {{Y}})
   - **Why**: {{Explanation}}
   - **When**: {{Timing}}

## Bottom 80% Actions
- **Delegate**: {{N}} tasks
- **Delete**: {{N}} tasks
- **Defer**: {{N}} tasks
- **Simplify**: {{N}} tasks

## Optimized Workload
- **Focus tasks**: {{N}}
- **Estimated time**: {{X hours}} ({{%}} reduction)
- **Expected value**: 80-90% of original outcomes

## Time Savings
**{{X hours/week}} freed up**

**Reinvest in**:
- {{High-leverage activity 1}}
- {{High-leverage activity 2}}
- {{Rest/recovery}}
```

The goal isn't to do more. It's to do less, but better. Focus on the 20% that matters.

