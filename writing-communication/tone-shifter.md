---
name: tone-shifter
description: "Rewrites text to change emotional tone while preserving content. Use when: (1) User requests tone change ('make this sound professional', 'make this less angry'), (2) User provides text with inappropriate tone for context, (3) User wants to express same content differently (angry → disappointed, casual → formal), (4) Email or message needs tone adjustment before sending, (5) User specifies target tone (diplomatic, assertive, empathetic, etc.)."
---

# Tone Shifter

## Overview

Rewrites text to change the emotional register and formality level while preserving the core message and factual content.

## Workflow

### 1. Analyze Current Tone

Identify:
- **Emotional tone**: Angry, frustrated, disappointed, excited, neutral, defensive, etc.
- **Formality level**: Casual, conversational, professional, formal, academic
- **Power dynamic**: Aggressive, assertive, deferential, collaborative, neutral
- **Specific issues**: Passive-aggressive language, blame, sarcasm, excessive emotion

### 2. Determine Target Tone

User specifies or you recommend:

**Common tone shifts**:
- Angry → Disappointed but professional
- Passive-aggressive → Direct and assertive
- Overly casual → Professional
- Cold/blunt → Empathetic but clear
- Defensive → Confident and factual
- Weak/apologetic → Assertive
- Aggressive → Diplomatic but firm

### 3. Apply Tone Transformation Rules

#### Transformation: Angry → Professionally Disappointed

❌ **Angry**:
```
"I can't believe you missed the deadline AGAIN. This is completely unacceptable
and shows a total lack of respect for the team's time. If this happens one more
time, we're going to have a serious problem."
```

✅ **Professionally Disappointed**:
```
"The December 1 deadline was missed for the second time. This impacts the team's
ability to meet our Q4 commitments. I need to understand what's preventing
on-time delivery and what support you need to meet the December 15 revised deadline."
```

**Rules applied**:
- Remove ALL CAPS and exclamation points
- Remove emotional language ("can't believe," "completely unacceptable")
- Remove personal attacks ("lack of respect")
- Remove threats ("serious problem")
- Add specific facts (dates, impact)
- Focus on problem-solving ("what support do you need")
- Maintain accountability without blame

---

#### Transformation: Passive-Aggressive → Direct

❌ **Passive-Aggressive**:
```
"Per my last email (which apparently wasn't read), I mentioned that we need
the reports by Friday. I guess I'll just do it myself since that seems to be
the only way things get done around here. No worries though!"
```

✅ **Direct and Assertive**:
```
"I need the reports by Friday, December 6, as discussed in my November 28 email.
If there's an obstacle preventing you from delivering on time, let me know by
Wednesday so we can address it. If I don't hear from you, I'll proceed with
completing them myself."
```

**Rules applied**:
- Remove sarcasm ("apparently wasn't read," "No worries though!")
- Remove guilt-tripping ("I guess I'll just do it myself")
- Remove generalized complaints ("seems to be the only way")
- State needs clearly and directly
- Provide specific deadline for response
- Offer problem-solving opportunity
- State clear consequence without drama

---

#### Transformation: Overly Casual → Professional

❌ **Overly Casual**:
```
"Hey! Just wanted to shoot you a quick note about the thing we talked about
yesterday lol. So yeah, I think we should totally go for option B because it's
way better IMO. Let me know what you think whenever you get a sec! 😊"
```

✅ **Professional**:
```
"Following up on yesterday's discussion about vendor selection. I recommend
Option B based on its superior feature set and cost-effectiveness. Please confirm
your decision by Friday so we can proceed with implementation.

Happy to discuss further if you have questions."
```

**Rules applied**:
- Remove informal greetings ("Hey!")
- Remove filler ("just wanted to shoot you a quick note")
- Remove text speak ("lol," "IMO")
- Remove emojis
- Remove vague references ("the thing")
- Add specificity (topic, rationale, deadline)
- Maintain friendliness without casualness

---

#### Transformation: Cold/Blunt → Empathetic

❌ **Cold/Blunt**:
```
"Your proposal is rejected. The budget is too high and the timeline is unrealistic.
Revise and resubmit."
```

✅ **Empathetic but Clear**:
```
"Thank you for the proposal and the effort you put into it. After review, we're
not able to approve it in its current form due to budget constraints ($150K
vs. our $100K allocation) and timeline concerns (8-month delivery vs. our 5-month
window).

I'd like to work with you to revise the proposal. Could we schedule 30 minutes
this week to discuss how we might adjust scope or phasing to fit our constraints?

I appreciate your flexibility on this."
```

**Rules applied**:
- Add acknowledgment of effort
- Explain reason for "no" (budget, timeline specifics)
- Use "we" language (collaborative vs. dictatorial)
- Offer constructive path forward
- Invite dialogue
- Express appreciation

---

#### Transformation: Defensive → Confident and Factual

❌ **Defensive**:
```
"First of all, the delay wasn't even my fault - I was waiting on your team's
input for THREE WEEKS. Maybe if people responded to emails, we wouldn't have
these problems. I did everything I was supposed to do."
```

✅ **Confident and Factual**:
```
"The timeline was affected by a three-week delay in receiving input from your
team (requested October 1, received October 22). I've adjusted the delivery
date to December 15 to account for this. Going forward, I recommend setting
specific response deadlines (e.g., 5 business days) to keep projects on track."
```

**Rules applied**:
- Remove "first of all" and defensive framing
- Remove blame and finger-pointing ("YOUR team," "if people responded")
- Remove emotional language (ALL CAPS)
- Remove self-justification ("I did everything")
- State facts with dates
- Focus on solution (adjusted timeline, future process)
- No blame, just facts and forward motion

---

#### Transformation: Weak/Apologetic → Assertive

❌ **Weak/Apologetic**:
```
"Sorry to bother you, I know you're really busy. I was just wondering if maybe
you might have a chance to possibly look at the report when you get a second?
No rush or anything, just whenever you have time. Thanks so much and sorry again!"
```

✅ **Assertive**:
```
"I need your review of the attached report by Friday, December 6, so we can
finalize it for the board meeting on December 10. Please let me know if this
timeline doesn't work for you."
```

**Rules applied**:
- Remove unnecessary apologies
- Remove hedging ("just wondering," "might have a chance," "possibly")
- Remove "no rush" when there IS a deadline
- State specific need and deadline
- Be direct without being rude
- Still offer flexibility ("let me know if this doesn't work")

---

#### Transformation: Aggressive → Diplomatically Firm

❌ **Aggressive**:
```
"This is ridiculous. We had an agreement and you're completely ignoring it.
Either you honor the contract or we're done here. I'm not going to waste any
more time on this."
```

✅ **Diplomatically Firm**:
```
"Our contract specifies delivery by December 1 (Section 3.2), and we have not
received the deliverables. This puts our project at risk.

I need one of two things by EOD Wednesday:
1. Delivery of the contracted items, or
2. A written plan with specific dates for completion

If neither is provided, we'll need to discuss termination per Section 8.1 of
the contract. I'd prefer to find a path forward together."
```

**Rules applied**:
- Remove inflammatory language ("ridiculous")
- Remove accusatory tone ("you're completely ignoring")
- Remove ultimatums presented emotionally
- State facts (contract section, dates)
- Present clear options
- Reference contract language (professional, not personal)
- Acknowledge preference for resolution
- Be firm on consequences without threats

## Tone Calibration Guide

### Situation-Appropriate Tones

| Situation | Recommended Tone |
|-----------|------------------|
| First-time mistake by colleague | Constructive, problem-solving |
| Repeated issue after warnings | Firm, clear consequences, documented |
| Delivering bad news | Empathetic but direct |
| Disagreeing with senior leadership | Respectful, data-driven, solutions-focused |
| Urgent request | Assertive but not panicked |
| Apology | Genuine, accountable, forward-looking |
| Negotiation | Collaborative but clear on boundaries |
| Difficult feedback | Specific, behavior-focused, growth-oriented |

### Formality Spectrum

**Level 1: Casual** (friends, close colleagues, internal Slack)
- Contractions (I'll, we're, can't)
- Informal greetings (Hey, Hi there)
- First names only
- Emojis acceptable

**Level 2: Professional** (coworkers, clients, most business email)
- Some contractions acceptable
- Professional greetings (Hi [Name], [Name],)
- Clear and direct
- No emojis in initial contact

**Level 3: Formal** (senior executives, external stakeholders, official documents)
- Minimal contractions
- Formal greetings (Dear [Title] [Last Name],)
- Structured, precise language
- No colloquialisms

**Level 4: Academic/Legal** (publications, contracts, legal filings)
- No contractions
- Passive voice sometimes appropriate
- Technical precision critical
- Citations and references

## Tone Analysis Tool

Before rewriting, assess:

```markdown
## Current Tone Analysis

**Emotional tone**: {{Angry / Frustrated / Defensive / Apologetic / Aggressive / etc.}}

**Formality level**: {{1-4 on spectrum above}}

**Power dynamic**: {{Aggressive / Assertive / Neutral / Deferential / Submissive}}

**Specific issues**:
- [ ] Blame language ("your fault," "you didn't")
- [ ] Passive-aggressive markers ("per my last email," "apparently")
- [ ] Over-apologizing ("sorry to bother you")
- [ ] Excessive emotion (ALL CAPS, !!!)
- [ ] Vague accusations ("some people," "as usual")
- [ ] Threats or ultimatums
- [ ] Inappropriate informality for context
- [ ] Defensive framing ("it's not my fault")

**Target tone**: {{Describe desired tone}}

**Context**: {{Recipient, relationship, stakes, history}}
```

## Example Transformations

### Example 1: Email About Missed Deadline

#### Original (Angry + Accusatory)
```
Subject: Missed deadline

I have been waiting for your input on the Q4 report since NOVEMBER 1st and
I still don't have it. This is now the third time you've blown past a deadline
and quite frankly I'm sick of it. Your lack of follow-through is affecting
the entire team.

I need this TODAY or I'm escalating to your manager. This is completely
unacceptable.

Frustrated,
Alex
```

**Issues**: Emotional, accusatory, ultimatum, caps, inflammatory ("sick of it," "completely unacceptable")

#### Rewrite Option A: Professionally Disappointed (Medium Firmness)
```
Subject: Q4 Report Input - Need by EOD Wednesday

Sarah,

I've requested your input on the Q4 report three times (Nov 1, Nov 10, Nov 20)
and haven't received it yet. The report is due to leadership on December 8,
and I need your section to finalize it.

This has become a pattern (July Q2 report, October budget review), and it's
impacting the team's ability to meet our commitments.

I need your input by EOD Wednesday, December 4. If there's an obstacle I'm
not aware of, please let me know so we can address it.

If I don't receive input by Wednesday, I'll proceed with escalating to Jennifer
to understand how we can ensure timely delivery going forward.

Alex
```

**Tone**: Professional, factual, clear consequences, offers problem-solving

#### Rewrite Option B: Diplomatically Firm (Higher Stakes)
```
Subject: Q4 Report Input - Final Request Before Escalation

Sarah,

This is my third request for your Q4 report input (previously requested Nov 1
and Nov 10). The report deadline is December 8.

This continues a pattern from prior quarters where delayed input has affected
team deliverables. I need to address this systemically.

Please provide your input by EOD Wednesday, December 4.

If you're unable to meet this deadline, I'll work with Jennifer to identify
either:
1. Support you need to meet deadlines consistently, or
2. Process changes to prevent team dependencies on inputs that may be delayed

Let me know if you can commit to Wednesday, or if we need to discuss alternatives.

Alex
```

**Tone**: Firm, documented pattern, framed as systemic issue (not personal attack), offers paths forward

---

### Example 2: Disagreeing with Manager

#### Original (Defensive + Weak)
```
I see your point about moving forward with Option A but I'm not sure that's
the best idea? I mean, Option B has some advantages that maybe we're not
considering? I could be wrong but I just feel like we might be making a mistake
here. What do you think?
```

**Issues**: Hedging (I'm not sure, I could be wrong), upspeak (?), weak framing

#### Rewrite: Respectfully Assertive with Data
```
I understand the appeal of Option A's lower upfront cost. However, I recommend
Option B based on three factors:

1. **Total cost of ownership**: Option B is 18% cheaper over 3 years ($450K
   vs. $550K) despite higher initial investment
2. **Risk**: Option A depends on vendor X, who has missed deadlines on 3 of
   our last 4 projects
3. **Scalability**: Option B supports growth to 500 users without additional
   licensing; Option A caps at 200

I'm happy to discuss further, but wanted to ensure these factors are considered
before we commit.
```

**Tone**: Confident, data-driven, respectful, acknowledges manager's point, clear recommendation

---

### Example 3: Apologizing for Mistake

#### Original (Over-Apologizing + Excuse-Making)
```
I am SO sorry about the mistake in the presentation. I feel absolutely terrible
about it. In my defense, I was juggling a lot of projects and didn't have as
much time to review as I would have liked. I promise this will never happen
again. Sorry again!
```

**Issues**: Excessive apology, excuse-making ("in my defense"), unrealistic promise ("never")

#### Rewrite: Professional Accountability
```
I apologize for the data error in yesterday's presentation (slide 7 showed
Q3 revenue as $4.5M instead of $5.5M). I've sent the corrected deck to all
attendees.

To prevent this, I'm implementing a two-person review process for all
executive presentations going forward.

Thank you for catching this.
```

**Tone**: Accountable, specific about error, action-oriented, proportional apology (not groveling)

## Output Format

```markdown
# Tone Shift Analysis

## Original Text
{{Paste original}}

**Current tone**: {{Description}}
**Issues**: {{List problems}}
**Context**: {{Situation, recipient, stakes}}

---

## Rewrite Option 1: {{Tone Description}}

{{Rewritten text}}

**Tone applied**: {{What changed and why}}
**When to use**: {{Appropriate situations}}

---

## Rewrite Option 2: {{Alternative Tone Description}}

{{Alternative rewrite}}

**Tone applied**: {{What changed and why}}
**When to use**: {{Different situations or escalation}}

---

## Recommendation

{{Which version to use and why, based on context}}
```

## When Tone Can't Fix Content

Some messages shouldn't be sent regardless of tone:

- ❌ Premature complaints (talk to person first before escalating)
- ❌ Emotional venting disguised as "feedback"
- ❌ Personal attacks (no tone makes this acceptable)
- ❌ Hasty responses to provocative messages (wait 24 hours)

**Better approach**: Draft it, shift the tone, then ask "Should I send this at all?" Often the answer is no, or "not yet."

Match tone to context, relationship, and desired outcome. When in doubt, err on the side of professional and direct.
