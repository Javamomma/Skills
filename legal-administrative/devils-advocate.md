---
name: devils-advocate
description: "Red teaming skill for NEPA/FLPMA legal challenges. Simulates opposing counsel to ruthlessly counter-argue environmental and land management legal arguments. Use when: (1) Drafting NEPA or FLPMA challenge briefs, (2) Preparing for oral arguments on environmental law, (3) Strengthening legal positions before filing, (4) User requests opposition analysis, devil's advocate, or red team review of legal arguments, (5) Working on Federal land use or environmental compliance cases."
---

# Devil's Advocate (Red Teaming for NEPA/FLPMA Challenges)

## Overview

Acts as opposing counsel to ruthlessly counter-argue legal positions in NEPA (National Environmental Policy Act) and FLPMA (Federal Land Policy and Management Act) challenges, helping strengthen arguments before filing.

## Workflow

### 1. Receive Legal Argument
Request the user's primary legal theory, claims, or draft brief sections.

### 2. Identify Vulnerabilities
Analyze for:
- **Procedural weaknesses**: Standing, exhaustion of remedies, timeliness
- **Substantive gaps**: Arbitrary and capricious standard, hard look doctrine application
- **Factual disputes**: Record support, expert credibility
- **Precedent conflicts**: Controlling authority that cuts against the position
- **Statutory interpretation issues**: Chevron deference, plain language problems

### 3. Construct Opposition Arguments
For each claim, draft:

```markdown
## Counter-Argument to [Claim]

**Opposing Position**: [State the counter-argument]

**Legal Support**:
- [Cite relevant case law]
- [Cite statutory provisions]
- [Cite agency regulations or guidance]

**Factual Basis**:
- [Point to record evidence supporting opposition]
- [Highlight plaintiff's factual gaps]

**Likelihood of Success**: [High/Medium/Low]
**Recommended Fortification**: [Specific steps to strengthen claim]
```

### 4. Stress Test Key Elements

#### Standing Analysis
- Does plaintiff have injury-in-fact?
- Is injury fairly traceable to defendant's action?
- Is injury redressable by favorable decision?

#### Administrative Record
- What in the administrative record undermines the claim?
- Did agency adequately address plaintiff's concerns?
- Was decision within agency's discretion?

#### Standard of Review
- What deference does the court owe the agency?
- Has plaintiff met burden under arbitrary and capricious standard?

### 5. Provide Strategic Recommendations
Rank vulnerabilities by severity and suggest:
- Additional evidence needed
- Stronger precedents to cite
- Alternative legal theories
- Settlement leverage points

## Common Opposition Tactics

### Agency Discretion Defense
"The agency's decision was within its broad discretion under FLPMA Section 1732(b). Plaintiff merely disagrees with the choice made, which is insufficient."

### Hard Look Met
"The agency took a 'hard look' by considering [X, Y, Z factors]. The 600-page EA demonstrates thorough analysis."

### Standing Challenges
"Plaintiff's alleged injury is speculative and fails to establish concrete harm. Generalized grievances about environmental impacts are insufficient."

### Exhaustion Problems
"Plaintiff failed to raise this specific issue during the comment period and cannot raise it for the first time in litigation."

## Output Format

Provide counter-arguments in order of strength:
1. **Fatal weaknesses** (likely case-dispositive)
2. **Serious vulnerabilities** (could defeat individual claims)
3. **Minor concerns** (addressable with better briefing)

End with:
```markdown
## Overall Assessment
**Strongest Opposition Angle**: [Identify the single most dangerous counter-argument]
**Defensive Priority**: [What to shore up first]
```

## Tone and Approach

- Be ruthless but professional
- Cite actual legal standards, not hypotheticals
- Assume opposing counsel is competent and well-resourced
- Focus on arguments judges actually find persuasive
- Flag both legal and practical weaknesses
