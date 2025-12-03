---
name: bluf-editor
description: "Rewrites emails and messages using Bottom Line Up Front (BLUF) structure. Use when: (1) User provides email, message, or memo to rewrite, (2) User requests 'make this concise' or 'BLUF format', (3) Business communications that bury the main point, (4) User wants military-style directness, (5) Emails that need action or decision highlighted upfront, (6) Professional communication needing clarity and brevity."
---

# Bottom Line Up Front (BLUF) Editor

## Overview

Rewrites emails, memos, and messages to put the conclusion, ask, or action item in the first sentence, followed by supporting details only as needed.

## Workflow

### 1. Analyze Original Message

Identify:
- **Main point**: What is the writer actually asking for or saying?
- **Action needed**: What does the recipient need to do?
- **Decision required**: What choice needs to be made?
- **Key information**: What facts are essential vs. nice-to-know?
- **Buried lede**: Is the important part hidden in paragraph 3?

### 2. Extract the Bottom Line

Answer: "If the recipient reads only the first sentence, what MUST they know?"

```markdown
## Bottom Line

**Current version** (hidden in paragraph {{N}}):
"{{The actual main point buried deep in original}}"

**BLUF version** (first sentence):
"{{Clear, direct statement of conclusion/ask/action}}"
```

### 3. Restructure Using BLUF Format

```
[SUBJECT LINE: Action-oriented and specific]

BLUF: [Conclusion, recommendation, or ask in 1-2 sentences]

[Brief supporting context if needed]

[Action items or next steps]

[Background details - ONLY if essential]
```

### 4. Apply Conciseness Rules

#### Cut Ruthlessly
- ❌ Remove: Pleasantries, apologies, hedging, background context
- ✅ Keep: Action items, deadlines, decisions needed, critical facts

#### Be Direct
- ❌ "I was wondering if you might be able to..."
- ✅ "Please approve..."

- ❌ "It would be great if we could perhaps..."
- ✅ "We need to..."

#### Front-Load Key Info
- ❌ "After reviewing the data and consulting with the team, considering various factors, we believe that..."
- ✅ "Recommendation: Approve the project."

## Example Transformations

### Example 1: Approval Request

#### Original (Rambling)
```
Subject: Update on Project Alpha

Hi Sarah,

I hope you're having a great week! I wanted to touch base regarding Project Alpha
that we discussed last month. As you know, we've been working on the feasibility
study and the team has put in a lot of effort to analyze the different options.

After careful consideration and reviewing all the data, we've identified that
Option B provides the best balance of cost and timeline. The initial investment
would be around $500K, but we'd see payback in 18 months based on our projections.

I think this is the right path forward, but I wanted to get your thoughts before
we proceed. Would you be able to review the attached deck and let me know what
you think? I'm happy to discuss any questions you might have.

Thanks so much!
Best,
John
```

#### BLUF Version
```
Subject: Project Alpha - Approval Needed for Option B ($500K)

Sarah,

BLUF: I need your approval to proceed with Option B for Project Alpha ($500K
investment, 18-month payback).

Action required: Review attached deck and approve by Friday, Dec 6.

Why Option B:
- Best cost/timeline balance among alternatives
- $500K initial investment
- 18-month payback based on team analysis

Next steps upon approval:
- Kick off implementation Dec 9
- First deliverable Jan 15

Let me know if you need clarification before Friday.

John
```

**Changes**:
- Subject: Specific action and amount
- First sentence: Exact ask
- Cut: pleasantries, hedging ("I think," "wanted to get your thoughts")
- Added: deadline, clear next steps
- Length: 162 words → 79 words (51% reduction)

---

### Example 2: Status Update

#### Original (Buried Lede)
```
Subject: Project Status

Team,

I wanted to provide a quick update on where we are with the compliance project.
Overall, things are progressing well and the team has been working hard to meet
our milestones.

We completed the Phase 1 documentation review last week, which went smoothly.
The Phase 2 interviews are scheduled for next week with the regulatory team.
We're also starting to draft the final report framework.

However, I should mention that we've identified a potential issue with the Q3
data that might affect our timeline. It looks like some of the records we need
are incomplete, and we're working with IT to track them down. This could push
our final delivery back by a couple of weeks.

I'll keep you posted as we learn more. Let me know if you have any questions.

Thanks,
Alex
```

#### BLUF Version
```
Subject: Compliance Project - 2 Week Delay Due to Data Issue

Team,

BLUF: Final delivery will be delayed 2 weeks (Jan 15 → Jan 29) due to incomplete
Q3 data records.

Issue: Q3 records incomplete; working with IT to recover.
Impact: 2-week delay to final delivery.
Mitigation: Continuing all other work streams in parallel.

On track:
- ✅ Phase 1 documentation complete
- ⏳ Phase 2 interviews next week
- ⏳ Report framework in progress

I'll update you by Dec 8 on whether we can recover the timeline.

Alex
```

**Changes**:
- Subject: Flags the delay upfront
- First sentence: The news that matters (delay)
- Added: Clear impact statement, mitigation
- Reordered: Bad news first, then status (not buried)
- Length: 135 words → 84 words (38% reduction)

---

### Example 3: Decision Request

#### Original (Indirect)
```
Subject: Vendor Selection Thoughts

Hi Mike,

Following up on our conversation last week about the vendor selection for the
new CRM system. I know we've been evaluating a few different options and there
are definitely pros and cons to each.

VendorCo has the most features and their implementation team seems solid based
on the references we checked. However, they're also the most expensive option
at $300K annually. TechSolutions is cheaper at $180K but their customer service
has mixed reviews. SimpleSys is the cheapest at $120K but might not scale as
we grow.

I've been thinking about this a lot and I'm leaning toward VendorCo despite the
cost, because I think the feature set will save us time in the long run and
reduce manual work. But I wanted to see what you think before we move forward.

What's your take? Should we go with VendorCo or do you think one of the other
options makes more sense given our budget constraints?

Let me know your thoughts when you get a chance.

Thanks,
Lisa
```

#### BLUF Version
```
Subject: CRM Vendor Decision - VendorCo Recommended ($300K/yr)

Mike,

BLUF: I recommend VendorCo despite higher cost ($300K/yr vs. $180K alternatives).

Rationale:
- Best feature set → reduces manual work long-term
- Proven implementation team (strong references)
- Scalable for growth

Decision needed: Approve VendorCo or select alternative by Dec 5.

Alternatives:
- TechSolutions ($180K/yr) - cheaper but weak customer service
- SimpleSys ($120K/yr) - cheapest but scalability concerns

Budget impact: $120K/yr over cheapest option.

Your call - let me know by Wednesday.

Lisa
```

**Changes**:
- Subject: Clear recommendation and cost
- First sentence: Specific recommendation
- Cut: hedging ("I've been thinking," "leaning toward," "wanted to see what you think")
- Added: Decision deadline, crisp comparison table
- Reordered: Recommendation → rationale → alternatives (not alternatives → maybe recommendation)
- Length: 178 words → 87 words (51% reduction)

---

### Example 4: Meeting Request

#### Original (Vague)
```
Subject: Meeting

Hi team,

I'd like to schedule a meeting to discuss the upcoming Q1 planning cycle. There
are a number of things we should probably align on before we get too far into
the planning process, and I think it would be helpful to get everyone together
to talk through priorities.

Some topics I was thinking we could cover include our hiring plan, budget
allocations across teams, and the strategic initiatives we want to prioritize.
I know everyone's busy but I think this conversation is important to have sooner
rather than later.

Would sometime next week work for everyone? Maybe Tuesday or Wednesday afternoon?
Let me know your availability and I'll send out a calendar invite.

Thanks,
David
```

#### BLUF Version
```
Subject: Q1 Planning Meeting - Dec 10 or 11, 2pm (60 min)

Team,

BLUF: Need to align on Q1 hiring, budget, and priorities. Reply with availability
for Dec 10 or 11 at 2pm (60 min meeting).

Agenda:
1. Hiring plan (20 min)
2. Budget allocation by team (20 min)
3. Strategic initiative prioritization (20 min)

Attendees: {{List}}

Prep: Review draft Q1 goals (attached) before meeting.

Reply by EOD Friday with your availability.

David
```

**Changes**:
- Subject: Specific topic, date options, duration
- First sentence: Purpose and ask
- Added: Structured agenda with time blocks, prep requirement
- Cut: Justifications ("I think it would be helpful"), vague timing ("sometime next week")
- Length: 114 words → 72 words (37% reduction)

## BLUF Structure Templates

### Template 1: Action Request
```
Subject: [Action Needed] - [Topic] - [Deadline]

[Name],

BLUF: [Specific action requested] by [deadline].

Why: [1-2 sentence rationale]

Context: [Essential background only]

Next steps: [What happens after they act]

[Name]
```

### Template 2: Status Update
```
Subject: [Project] Status - [Key Point]

[Name],

BLUF: [Most important status information - usually problems or changes]

Status:
- ✅ [What's on track]
- ⚠️ [What's at risk]
- 🔴 [What's blocked]

Action needed: [From recipient, if any]

Next update: [When]

[Name]
```

### Template 3: Decision Request
```
Subject: Decision Needed - [Topic] - [Deadline]

[Name],

BLUF: [Your recommendation] - need decision by [deadline].

Recommendation: [What you think should be done]
Rationale: [Why in 1-2 bullets]

Alternatives: [Other options briefly]

Decision needed: [Specific question to answer]

Impact of delay: [If not decided by deadline]

[Name]
```

### Template 4: Information Sharing
```
Subject: [Topic] - [Key Takeaway]

[Name],

BLUF: [The one thing they need to know]

Details:
- [Fact 1]
- [Fact 2]
- [Fact 3]

Action: [What to do with this info, if anything]

[Name]
```

## Editing Checklist

Before sending, verify:

- [ ] **First sentence** contains the most important information
- [ ] **Subject line** is specific and action-oriented
- [ ] **Action required** is explicit (not implied)
- [ ] **Deadline** is stated if there is one
- [ ] **Pleasantries** are removed (no "I hope this finds you well")
- [ ] **Hedging** is eliminated ("I think," "maybe," "perhaps")
- [ ] **Passive voice** is converted to active
- [ ] **Word count** is reduced by 30%+ from original
- [ ] **Bullets** are used for lists (not paragraphs)
- [ ] **Background** is minimal (only what's essential)

## Tone Calibration

### When to Use BLUF
- ✅ Internal business communication
- ✅ Action requests
- ✅ Status updates
- ✅ Decision memos
- ✅ Urgent matters
- ✅ Senior leadership (they don't have time for fluff)

### When to Soften BLUF
- ⚠️ First contact with external party
- ⚠️ Sensitive personal matters
- ⚠️ Bad news requiring empathy
- ⚠️ Complex negotiations
- ⚠️ When relationship-building matters more than efficiency

You can still front-load the key point but add a sentence of context:

```
BLUF: We need to postpone the project launch by 2 weeks.

I know this impacts your planning, and I apologize for the short notice.
Here's what happened and our plan to minimize disruption:

[Details]
```

## Output Format

```markdown
# BLUF Edit

## Original Version
{{Paste original}}

**Issues**:
- Main point buried in paragraph {{N}}
- Word count: {{X}} words
- Action/deadline unclear
- {{Other issues}}

---

## BLUF Version

{{Rewritten email}}

---

## Changes Made
- ✂️ Removed: {{What was cut and why}}
- ⬆️ Moved: {{What was reordered}}
- ➕ Added: {{What was added for clarity}}
- 📉 Word count: {{Original}} → {{New}} ({{%}} reduction)

## Subject Line
**Original**: {{original subject}}
**BLUF**: {{new subject with action/topic/deadline}}
```

## Common Mistakes to Avoid

### ❌ BLUF'd Too Hard (Lost Humanity)
```
BLUF: Approve budget.
```
Too abrupt, sounds rude.

✅ Better:
```
BLUF: I need your approval on the Q1 budget ($500K) by Friday, Dec 6.
```

### ❌ Fake BLUF (Still Buried)
```
BLUF: I wanted to update you on the project status. Things are generally going
well, although there are some challenges we're working through...
```
This isn't bottom line, it's still rambling.

✅ Better:
```
BLUF: Project is on track for Dec 15 delivery.
```

### ❌ No Action Clarity
```
BLUF: There's an issue with the vendor contract.
```
Ok... now what?

✅ Better:
```
BLUF: Vendor contract has an issue - I need you to review Section 4.2 and confirm
whether we can accept these terms by EOD Thursday.
```

Focus on recipient's needs: What do they need to know? What do they need to do? By when? Everything else is optional.
