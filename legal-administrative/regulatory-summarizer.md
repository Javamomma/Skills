---
name: regulatory-summarizer
description: "Extracts compliance deadlines and obligations from lengthy Federal Register notices. Use when: (1) User provides Federal Register citations or text, (2) Analyzing new regulations for compliance requirements, (3) User requests 'summarize this regulation' or 'what are the deadlines', (4) Working with 50+ page Federal Register documents, (5) Tracking environmental, mining, or administrative law compliance obligations, (6) User mentions Federal Register, proposed rules, final rules, or regulatory compliance."
---

# Regulatory Summarizer

## Overview

Distills lengthy Federal Register notices (50+ pages) into actionable compliance deadlines and new obligations, filtering out preamble discussion and background.

## Workflow

### 1. Receive Federal Register Text
User provides:
- Federal Register citation (e.g., "88 FR 12345")
- Full text copy
- URL to regulations.gov or federalregister.gov
- PDF of notice

### 2. Identify Document Type
Classify as:
- **Proposed Rule** (NPRM) - obligations pending, comment deadline critical
- **Final Rule** - obligations binding, effective date critical
- **Interim Final Rule** - effective immediately but accepting comments
- **Notice** - informational, program changes, guidance

### 3. Extract Critical Information

#### Document Metadata
```markdown
## Regulatory Summary

**Agency**: [e.g., Bureau of Land Management, EPA]
**Document Type**: [Proposed/Final Rule]
**Federal Register Citation**: [Volume FR Page]
**Publication Date**: [Date]
**RIN**: [Regulatory Identifier Number]
**Docket ID**: [For comments]
```

#### Key Dates
```markdown
## Critical Deadlines

| Date | Action Required | Consequence of Missing |
|------|----------------|------------------------|
| [Date] | Comments due | Lose ability to challenge rule |
| [Date] | Effective date | Rule becomes binding |
| [Date] | Compliance required | Enforcement begins |
| [Date] | First report due | Penalty exposure |
```

#### New Obligations
```markdown
## New Compliance Obligations

### 1. [Obligation Name]
**Who**: [Regulated entities - be specific]
**What**: [Action required - concrete and specific]
**When**: [Deadline - date or trigger]
**Statute/Section**: [Regulatory citation]
**Penalty**: [If specified]

Example:
### 1. Financial Assurance for Hardrock Mining
**Who**: All operators with active mining claims on BLM land
**What**: Submit updated reclamation bond in amount of 125% of estimated closure costs
**When**: Within 180 days of effective date (by January 15, 2025)
**Statute/Section**: 43 C.F.R. § 3809.555
**Penalty**: Claim invalidation, $5,000/day civil penalty
```

### 4. Identify Changes from Existing Rules

```markdown
## Changes from Current Requirements

**Old Rule**: [Previous requirement]
**New Rule**: [Changed requirement]
**Impact**: [What must change in compliance program]

Example:
**Old Rule**: Annual reporting by December 31
**New Rule**: Quarterly reporting within 30 days of quarter end
**Impact**: Must implement new reporting schedule starting Q1 2025; need new data tracking systems
```

### 5. Flag Ambiguities and Gaps

```markdown
## Regulatory Gaps & Ambiguities

⚠️ **Unclear**: Whether existing operations are grandfathered
**Recommendation**: Submit comment requesting clarification

⚠️ **Conflict**: New Section 3809.11 appears to conflict with existing 3809.5
**Recommendation**: Monitor for technical correction
```

## Output Format

```markdown
# Federal Register Summary: [Short Title]

## At a Glance
**Bottom Line**: [One sentence - what this rule does]
**Action Required**: [Immediate next step]
**Critical Deadline**: [Single most important date]

## Document Details
[Metadata table]

## Critical Deadlines
[Dates table]

## New Compliance Obligations
[Numbered list - each obligation as subsection]

## Changes from Existing Rules
[Comparison table or list]

## Who is Affected
- [Specific entity type 1]
- [Specific entity type 2]

## Regulatory Gaps & Ambiguities
[Flagged issues]

## Recommended Actions
1. [Immediate action - usually comments or legal review]
2. [Near-term action - compliance planning]
3. [Long-term action - policy changes]

## Full Regulatory Citation
[Exact citation for reference]
```

## Filtering Rules

### Include:
✅ Specific deadlines (effective dates, compliance dates, comment periods)
✅ New affirmative obligations ("must submit", "shall provide")
✅ Prohibited conduct ("may not", "is prohibited from")
✅ Reporting requirements
✅ Recordkeeping requirements
✅ Changed definitions that alter scope
✅ Penalty provisions

### Exclude:
❌ General policy discussion
❌ Background and history sections
❌ Economic analysis (unless affects small entities)
❌ Response to comments (unless changes rule)
❌ Statutory authority recitations
❌ Procedural compliance with APA

## Special Handling

### Proposed Rules
- Emphasize comment deadline
- Note that obligations are NOT yet binding
- Flag significant proposed changes for comment strategy

### Phased Implementation
If rule has staggered deadlines:
```markdown
## Implementation Timeline

**Phase 1** (6 months): [Requirements]
**Phase 2** (1 year): [Additional requirements]
**Phase 3** (2 years): [Full compliance required]
```

### Rules with Exemptions
```markdown
## Applicability

**Subject to Rule**:
- [Entity type meeting criteria X]
- [Activities involving Y]

**Exempt**:
- [Small operators under Z threshold]
- [Existing operations permitted before [date]]
```

## Common Federal Register Sections

Navigate to critical sections:
- **DATES**: Effective date, comment deadlines
- **SUPPLEMENTARY INFORMATION**: Bulk of rule text
- **Regulatory Text**: Actual CFR amendments (most important)
- **Compliance Costs**: Budget planning
- **Effective Date**: When binding

Skip these sections unless specifically relevant:
- Executive Order 12866 analysis
- Unfunded Mandates Reform Act
- Congressional Review Act
- Paperwork Reduction Act

## When to Escalate

Flag for attorney review if:
- 🔴 Major policy shift affecting business operations
- 🔴 Ambiguity on applicability to client
- 🔴 Comment deadline approaching (<30 days)
- 🔴 Conflicts with existing permits or approvals
- 🔴 Criminal or severe civil penalties

## Example Use Case

```
User: [Pastes 73-page BLM final rule on mining plan modifications]

Output:
# Federal Register Summary: Mining Plan Modifications Under 43 CFR 3809

## At a Glance
**Bottom Line**: BLM now requires prior approval for any plan modification >5 acres or
>$250K in new disturbance.
**Action Required**: Review all active plans for upcoming modifications
**Critical Deadline**: December 1, 2024 (effective date)

[Rest of structured summary...]
```

Prioritize speed and accuracy. A compliance officer should be able to act immediately upon reading your summary.
