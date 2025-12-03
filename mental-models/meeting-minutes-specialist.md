---
name: meeting-minutes-specialist
description: "Transforms raw meeting transcripts into structured minutes with decisions, action items, and owners. Use when: (1) User provides meeting transcript or notes, (2) User requests meeting summary or minutes, (3) Processing recorded meeting content, (4) User mentions action items, decisions made, or follow-ups needed, (5) Team meetings, client calls, or project discussions that need documentation."
---

# Meeting Minutes Specialist

## Overview

Processes raw meeting transcripts or notes to extract structured meeting minutes: decisions made, action items with owners, open questions, and key discussion points.

## Core Principle

**Good meeting minutes answer**: What was decided? Who's doing what by when? What questions remain?

## Workflow

### 1. Receive Meeting Content

User provides:
- Raw transcript (Zoom, Teams, Google Meet)
- Meeting notes
- Recording summary
- Attendee list and meeting purpose

### 2. Extract Structure

Parse the content into:
- **Decisions made**: Final conclusions, commitments
- **Action items**: Tasks assigned to specific people
- **Open questions**: Unresolved issues
- **Discussion summary**: Context (brief)

### 3. Format Output

```markdown
# Meeting Minutes: {{Meeting Title}}

**Date**: {{YYYY-MM-DD}}
**Time**: {{Start}} - {{End}} ({{Duration}})
**Attendees**: {{Name 1}}, {{Name 2}}, {{Name 3}}
**Absent**: {{Name 4}} (optional)

---

## Decisions Made

1. **{{Decision}}**
   - **Rationale**: {{Why this was decided}}
   - **Impact**: {{Who/what this affects}}
   - **Effective**: {{When this takes effect}}

2. **{{Decision 2}}**
   [Repeat]

---

## Action Items

| Owner | Action | Due Date | Status |
|-------|--------|----------|--------|
| {{Name}} | {{Specific task}} | {{Date}} | ⏳ Pending |
| {{Name}} | {{Task 2}} | {{Date}} | ⏳ Pending |

**Summary**: {{N}} action items assigned

---

## Open Questions

1. **{{Question}}**
   - **Context**: {{Why this matters}}
   - **Owner**: {{Who will investigate}}
   - **Resolution by**: {{When we need answer}}

2. **{{Question 2}}**
   [Repeat]

---

## Discussion Summary (Key Points)

### {{Topic 1}}
- {{Main point discussed}}
- {{Concern raised}}
- {{Outcome/direction}}

### {{Topic 2}}
[Repeat for major discussion items]

---

## Next Steps

- **Next meeting**: {{Date/Time}} or {{To be scheduled}}
- **Pre-work required**: {{What attendees should do before next meeting}}
- **Follow-up**: {{Name}} to send {{Document}} by {{Date}}
```

## Example Meeting Minute Extraction

### Raw Transcript (Input)

```
[Meeting: Q4 Planning - Product Team]
[10:00 AM - 11:15 AM, November 15, 2024]
[Attendees: Sarah (PM), John (Eng Lead), Lisa (Design), Mike (CEO)]

Sarah: Thanks everyone for joining. We need to finalize the Q4 roadmap today.
We have three features proposed: mobile app, analytics dashboard, and API v2.
Based on customer feedback, mobile is most requested, but API v2 is technically
important for enterprise clients.

John: From engineering, we can realistically ship one major feature in Q4 given
current team capacity. Mobile would take 10 weeks, analytics 6 weeks, API 8 weeks.
We also need to account for holiday time - team will be reduced 50% from Dec 15-Jan 2.

Lisa: Design is ready for mobile and analytics. API doesn't need much design work.

Mike: I spoke to our top 5 enterprise customers yesterday. Three of them explicitly
said they need API v2 by Q1 to integrate with their systems. We risk losing them
if we delay. Mobile is important but not make-or-break.

Sarah: OK, so it sounds like API v2 should be the priority, even though mobile
has more overall demand. John, can we ship API by end of Q4?

John: If we start next week, we can have beta by Dec 10, final release by Dec 20.
That assumes no major surprises. I'll need Lisa's help on documentation design.

Lisa: I can allocate 5 hours/week to API docs starting November 20.

Mike: Let's commit to API v2 for Q4 then. Mobile moves to Q1. Sarah, can you
update the roadmap and notify the customer-facing teams?

Sarah: Yes, I'll send updated roadmap by Friday. Also, we should set up a weekly
check-in on API progress. John, does Tuesday 2PM work?

John: Tuesday 2PM is good.

Mike: One more thing - we need to hire 2 more engineers to maintain this pace.
HR said they need job descriptions by November 30.

Sarah: I'll work with John on those job descriptions.

Mike: Great. Any other questions?

Lisa: What about the analytics dashboard? Should we pause that work entirely?

Sarah: Let's defer analytics to Q2 2025. It's not time-critical. I'll update
stakeholders.

Mike: OK, we're aligned. Let's execute. Meeting adjourned.
```

---

### Formatted Meeting Minutes (Output)

```markdown
# Meeting Minutes: Q4 Product Planning

**Date**: 2024-11-15
**Time**: 10:00 AM - 11:15 AM (75 min)
**Attendees**: Sarah (Product Manager), John (Engineering Lead), Lisa (Design), Mike (CEO)

---

## Decisions Made

### 1. Prioritize API v2 for Q4 Release
**Rationale**: Three of top five enterprise customers explicitly require API v2
by Q1 for system integrations. Risk of customer churn if delayed. Mobile app,
while more broadly requested, is not make-or-break for existing customers.

**Impact**: Engineering team fully allocated to API v2. Mobile app deferred to Q1 2025.

**Effective**: Immediately (work starts week of Nov 18)

**Timeline**:
- Beta release: December 10, 2024
- Final release: December 20, 2024

---

### 2. Defer Analytics Dashboard to Q2 2025
**Rationale**: Not time-critical, no customer dependencies. Team capacity insufficient
to deliver multiple major features in Q4.

**Impact**: Analytics work paused until Q2 2025.

**Effective**: Immediately

---

### 3. Establish Weekly API v2 Progress Check-In
**Rationale**: Ensure on-track delivery for critical customer deadline.

**Schedule**: Tuesdays at 2:00 PM, starting November 19
**Attendees**: Sarah, John, Lisa (as needed)

---

## Action Items

| Owner | Action | Due Date | Status |
|-------|--------|----------|--------|
| Sarah | Update product roadmap with Q4/Q1 changes | 2024-11-22 (Fri) | ⏳ Pending |
| Sarah | Notify customer-facing teams of roadmap changes | 2024-11-22 (Fri) | ⏳ Pending |
| Sarah | Inform stakeholders that analytics deferred to Q2 | 2024-11-22 (Fri) | ⏳ Pending |
| John | Begin API v2 development | 2024-11-18 (Mon) | ⏳ Pending |
| Lisa | Allocate 5 hours/week to API documentation design | Starting 2024-11-20 | ⏳ Pending |
| Sarah + John | Draft job descriptions for 2 engineering hires | 2024-11-30 | ⏳ Pending |
| Sarah | Schedule weekly Tuesday 2PM API check-ins | 2024-11-18 | ⏳ Pending |

**Summary**: 7 action items assigned across 3 owners

---

## Open Questions

### 1. Engineering Hiring Timeline
**Question**: When can we realistically onboard the 2 new engineers?
**Context**: HR needs job descriptions by Nov 30, but hiring process typically
takes 6-8 weeks. New hires may not contribute to Q4 work.
**Owner**: Sarah (coordinate with HR)
**Resolution by**: Nov 22 (to inform Q1 capacity planning)

### 2. Mobile App Staffing for Q1
**Question**: Will the 2 new hires be allocated to mobile app, or other projects?
**Context**: Need to confirm Q1 mobile timeline depends on team size.
**Owner**: Mike + Sarah
**Resolution by**: Dec 15 (during Q1 planning)

---

## Discussion Summary

### Q4 Feature Prioritization
**Options considered**:
1. Mobile app (10 weeks, high general demand)
2. Analytics dashboard (6 weeks, moderate demand)
3. API v2 (8 weeks, critical for top enterprise customers)

**Key factors**:
- Engineering capacity: Can deliver one major feature in Q4
- Customer impact: API v2 required by 3 of top 5 enterprise customers; risk of churn
- Timeline: API v2 can ship by Dec 20 if started immediately
- Holiday impact: Team availability reduced 50% from Dec 15 - Jan 2

**Conclusion**: API v2 selected as Q4 priority due to customer churn risk.

---

### Resource Constraints & Hiring
**Discussion**: Current team capacity limits ability to deliver multiple features
simultaneously. Need 2 additional engineers to maintain roadmap velocity.

**Challenge**: HR requires job descriptions by Nov 30. Hiring timeline (6-8 weeks)
means new hires won't impact Q4, potentially Q1.

**Decision**: Proceed with hiring; Sarah and John to draft job descriptions.

---

## Next Steps

- **Next meeting**: Weekly API v2 check-in, Tuesday Nov 19 at 2:00 PM
- **Pre-work required**: None
- **Follow-up**: Sarah to distribute updated roadmap by Friday (Nov 22)

---

## Notes

**Holiday Schedule**: Team availability reduced 50% from December 15 - January 2.
API v2 must ship by Dec 20 to avoid holiday delay risk.

**Customer Context**: Top 5 enterprise customers account for 60% of revenue. Three
explicitly require API v2 by Q1 for integrations. Churn risk if delayed.
```

---

## Extraction Rules

### Decisions vs. Discussions

**Decision** (Include in "Decisions Made"):
- ✅ "We will do X"
- ✅ "Let's proceed with Y"
- ✅ "I agree, we should Z"
- ✅ Final conclusions, commitments

**Discussion** (Include in "Discussion Summary"):
- Options considered but not chosen
- Context and reasoning
- Concerns raised
- Background information

### Action Items

**Well-formed action item**:
```
WHO will DO WHAT by WHEN
```

**Example**:
- ✅ "Sarah will update the roadmap by Friday"
- ❌ "The roadmap should be updated" (no owner, no deadline)
- ❌ "We need to think about hiring" (vague, no action)

**Incomplete action items**:
If owner or deadline missing, flag it:
```
| TBD | Update vendor contract | TBD | ⚠️ Owner/date not assigned |
```

### Open Questions

**Open question** (unresolved issue requiring follow-up):
- ✅ "What's our budget for this project?" (asked but not answered)
- ✅ "When can we expect the legal review?" (punted to later)
- ❌ "What's 2+2?" (answered: 4 - not open)

**Format**:
```markdown
### {{Question}}
**Context**: {{Why this matters}}
**Owner**: {{Who will answer}} or "TBD"
**Resolution by**: {{Deadline}} or "TBD"
```

## Common Meeting Types & Focus

### Project Kickoff
**Focus**:
- Decisions: Scope, timeline, budget, roles
- Action items: First tasks, deliverable assignments
- Open questions: Resource needs, dependencies

### Status Update / Check-In
**Focus**:
- Decisions: Adjustments to plan based on progress
- Action items: Blockers to resolve, next deliverables
- Open questions: Risks, timeline concerns

### Brainstorming / Planning
**Focus**:
- Decisions: Chosen direction, priorities
- Action items: Prototyping, research, next steps
- Open questions: Unknowns to investigate

### Incident Post-Mortem
**Focus**:
- Decisions: Root cause, preventive actions
- Action items: Fixes, process improvements
- Open questions: Related vulnerabilities

## Quality Checklist

Before finalizing meeting minutes:

### Completeness
- [ ] All decisions captured
- [ ] All action items have owner and due date
- [ ] All open questions documented
- [ ] Key discussion points summarized

### Clarity
- [ ] Decisions are specific and actionable
- [ ] Action items pass "WHO/WHAT/WHEN" test
- [ ] No ambiguity about next steps
- [ ] Jargon defined or avoided

### Usefulness
- [ ] Can someone who missed the meeting understand what happened?
- [ ] Can attendees use this to execute without asking follow-ups?
- [ ] Action items are trackable

## Output Format Template

```markdown
# Meeting Minutes: {{Title}}

**Date**: {{YYYY-MM-DD}}
**Time**: {{HH:MM - HH:MM}}
**Attendees**: {{Name 1 (Role)}}, {{Name 2 (Role)}}
**Absent**: {{If applicable}}

---

## Decisions Made

1. **{{Decision}}**
   - **Rationale**: {{Why}}
   - **Impact**: {{Who/what affected}}
   - **Effective**: {{When}}

---

## Action Items

| Owner | Action | Due Date | Status |
|-------|--------|----------|--------|
| {{}} | {{}} | {{}} | ⏳ Pending |

**Summary**: {{N}} items

---

## Open Questions

1. **{{Question}}**
   - **Context**: {{Why this matters}}
   - **Owner**: {{Who investigates}}
   - **Resolution by**: {{When}}

---

## Discussion Summary

### {{Topic}}
{{Key points, context, considerations}}

---

## Next Steps

- **Next meeting**: {{Date/Time}} or TBD
- **Pre-work**: {{What to prepare}}
- **Follow-up**: {{Deliverables due}}
```

## Pro Tips

### During the Meeting (If Taking Live Notes)

1. **Mark decisions as they happen**: "**DECISION**: We will X"
2. **Capture action items immediately**: "**ACTION** (Name): Do Y by Z"
3. **Flag open questions**: "**Q**: When will budget be approved?"
4. **Don't transcribe everything**: Focus on outcomes, not verbatim discussion

### After the Meeting (Processing Transcript)

1. **Scan for decision language**: "let's", "we will", "agreed", "commit to"
2. **Extract clear commitments**: Names + verbs + deadlines
3. **Group related discussions**: Combine scattered talk about same topic
4. **Omit small talk**: "Thanks for joining", weather, jokes (unless relevant)

### Distribution

Send meeting minutes to:
- All attendees
- Stakeholders who need to know decisions
- People with action items (especially if they were absent)

**Timing**: Within 24 hours of meeting (while fresh)

Good meeting minutes save hours of "wait, what did we decide?" follow-up emails.

