---
name: discovery-miner
description: "Analyzes evidence and testimony for contradictions, timeline inconsistencies, and impeachment opportunities. Use when: (1) User provides deposition transcripts, witness statements, or documentary evidence, (2) Preparing for cross-examination or trial, (3) User requests 'find contradictions' or 'analyze this testimony', (4) Comparing multiple witness accounts of same events, (5) Building impeachment strategy, (6) Working with large volumes of discovery documents in litigation."
---

# Discovery Miner

## Overview

Specialized analysis tool for finding contradictions, timeline inconsistencies, and factual discrepancies across depositions, witness statements, declarations, expert reports, and documentary evidence.

## Workflow

### 1. Receive Evidence Materials
User provides:
- Deposition transcripts
- Witness declarations/affidavits
- Expert reports
- Email chains
- Meeting notes
- Investigation reports
- Prior testimony (preliminary hearings, other cases)

### 2. Build Evidence Matrix

Create structured database of factual assertions:

```markdown
## Evidence Matrix

| Source | Page/Line | Date | Witness/Author | Factual Claim |
|--------|-----------|------|----------------|---------------|
| Smith Depo | 45:12-18 | 5/3/23 | Smith | "I first learned about contamination in June 2022" |
| Smith Email | Bates 0023 | 4/15/22 | Smith | "Per our discussion about the contamination issue..." |
| Jones Depo | 123:5-8 | 5/10/23 | Jones | "Smith told me about it in April 2022" |
```

### 3. Identify Contradiction Types

#### Type 1: Internal Contradictions (Same Witness)
Same person says inconsistent things in:
- Same deposition (different pages)
- Different depositions
- Deposition vs. declaration
- Deposition vs. emails/documents

#### Type 2: External Contradictions (Different Witnesses)
Different people give conflicting accounts of:
- Same event
- Who said what
- Who was present
- What happened when

#### Type 3: Timeline Impossibilities
Claims that cannot all be true based on:
- Physical impossibility (can't be two places at once)
- Logical impossibility (A claims X happened before Y, B claims reverse)
- Documentary evidence proving different sequence

#### Type 4: Document Contradictions
Testimony contradicted by:
- Emails (timestamp proof)
- Calendar entries
- Meeting minutes
- Text messages
- GPS/phone data
- Financial records

### 4. Output Contradiction Analysis

For each identified contradiction:

```markdown
### Contradiction #[N]: [Short Description]

**Type**: [Internal/External/Timeline/Documentary]
**Severity**: 🔴 Fatal / 🟡 Significant / 🟢 Minor
**Impeachment Value**: [High/Medium/Low]

**Statement 1**:
- **Source**: [Deposition, page:line or document Bates number]
- **Date**: [When statement was made]
- **Witness**: [Who said it]
- **Quote**: "[Exact language]"
- **Context**: [What question prompted this, surrounding facts]

**Statement 2** (Contradictory):
- **Source**: [Different source]
- **Date**: [When this was said/written]
- **Witness**: [Same or different person]
- **Quote**: "[Exact contradictory language]"
- **Context**: [Circumstances]

**The Contradiction**:
[Explain clearly why these cannot both be true]

**Impeachment Strategy**:
1. [Step 1: Lock witness into Statement 2]
2. [Step 2: Introduce Statement 1]
3. [Step 3: Confront with contradiction]

**Sample Cross-Examination**:
```
Q: You testified at your deposition that [Statement 1], correct?
A: [Expected answer]
Q: And that testimony was under oath?
A: Yes.
Q: Let me show you Exhibit 47, your email dated [date]. You wrote "[Statement 2]", correct?
A: [Expected answer]
Q: So which is true - [Statement 1] or [Statement 2]?
```

**Corroborating Evidence**:
- [Other evidence supporting Statement 2]
- [Why Statement 1 is false]

**Defensive Explanations to Anticipate**:
- [What witness will say to explain away contradiction]
- [How to close off that escape route]
```

### 5. Timeline Reconstruction

Build chronology from all sources:

```markdown
## Timeline Analysis

| Date | Event | Source(s) | Conflicts |
|------|-------|-----------|-----------|
| 4/15/22 | Smith sent email re: contamination | Email Bates 0023 | ⚠️ Contradicts Smith depo claim he learned about it in June |
| 4/20/22 | Smith-Jones meeting | Jones depo 45:12; calendar | ✓ Consistent |
| 6/1/22 | Smith claims first knowledge | Smith depo 12:3 | 🔴 Proven false by 4/15/22 email |
```

**Timeline Impossibilities**:
```markdown
### Impossible Sequence: [Description]

**Smith's Account**:
1. Event A happened (June 1)
2. Then Event B happened (June 15)
3. Event B caused Event C (June 20)

**Documentary Evidence**:
- Email shows Event C occurred on May 30 (Bates 0045)
- Therefore Event B could not have caused Event C
- Smith's causal claim is impossible

**Impeachment Value**: 🔴 Fatal - Destroys Smith's causation theory
```

### 6. Credibility Damage Assessment

For each witness, summarize credibility issues:

```markdown
## Witness Credibility: [Name]

**Provable False Statements**: [Number]
**Significant Contradictions**: [Number]
**Memory Failures on Key Facts**: [Number]

**Most Damaging Contradictions**:
1. [#1 - brief description - why it matters]
2. [#2 - brief description - why it matters]
3. [#3 - brief description - why it matters]

**Cross-Examination Priority**:
- 🎯 Lead with: [Strongest contradiction]
- Follow with: [Supporting contradictions]
- Close with: [Credibility question]

**Overall Assessment**:
[Witness] has [number] provable false statements and [number] significant
contradictions, particularly regarding [key issue]. This testimony is
[reliable/unreliable] on the critical issue of [X].
```

## Analysis Techniques

### Keyword Timeline Extraction
Search for date indicators:
- "In [month/year]..."
- "Before/after [event]"
- "First time I..."
- "When I learned..."
- Email timestamps
- Calendar entries

### Causal Chain Testing
```
Claimed: A caused B caused C
Test: Can all links be proven?
- Is timing consistent?
- Is mechanism plausible?
- Do documents support?
```

### Knowledge Timeline
Track when witness claims to have learned key facts:
```markdown
## Knowledge Timeline: Contamination Issue

**Smith's Claimed Knowledge**:
- First aware: "June 2022" (Smith Depo 12:3)

**Documentary Evidence of Earlier Knowledge**:
- April 15, 2022: Email discussing "contamination issue" (Bates 0023)
- March 3, 2022: Attended meeting re: environmental testing (Calendar, Jones depo)
- February 2022: Received lab report (Bates 0156)

**Conclusion**: Smith had knowledge at least 4 months before claimed
```

### Motive to Lie Analysis
Flag areas where witness has reason to be untruthful:
- Personal liability
- Company loyalty
- Financial interest
- Embarrassment
- Prior inconsistent position

## Output Format

```markdown
# Discovery Analysis: [Case Name/Topic]

## Executive Summary
**Total Contradictions Identified**: [Number]
- 🔴 Fatal: [Number]
- 🟡 Significant: [Number]
- 🟢 Minor: [Number]

**Most Impeachable Witness**: [Name] - [X] contradictions
**Strongest Impeachment**: [Brief description]

## Critical Contradictions
[Detailed analysis of each 🔴 fatal contradiction]

## Significant Contradictions
[Detailed analysis of each 🟡 significant contradiction]

## Timeline Impossibilities
[Chronological analysis with conflicts flagged]

## Witness Credibility Assessments
[For each key witness]

## Cross-Examination Roadmap
### For [Witness 1]
1. [First impeachment topic]
2. [Second impeachment topic]
3. [Credibility finale]

## Documentary Evidence to Prepare as Exhibits
- [ ] Exhibit A: [Email contradicting testimony]
- [ ] Exhibit B: [Deposition excerpt]
- [ ] Exhibit C: [Timeline demonstrative]

## Recommended Follow-Up Discovery
- [Additional depositions needed]
- [Document requests to confirm contradictions]
- [Interrogatories to lock in positions]
```

## Red Flags Warranting Deep Analysis

- 🚩 "I don't recall" on central facts witness should remember
- 🚩 Overly specific memory of minor details, vague on major events
- 🚩 Testimony that perfectly tracks client's legal theory
- 🚩 Sudden memory improvement from first to second deposition
- 🚩 Flat contradictions of documentary evidence
- 🚩 Convenient timeline that avoids liability

## Verification Steps

Before finalizing analysis:
- [ ] All contradictions cite specific page:line or Bates numbers
- [ ] Exact quotes provided, not paraphrases
- [ ] Impeachment value assigned based on case theory
- [ ] Cross-examination samples are concrete and usable
- [ ] Timeline is chronologically accurate
- [ ] Corroborating evidence identified for each contradiction

Focus on contradictions that matter to case outcome, not trivial inconsistencies. Every flagged contradiction should have clear litigation value.
