---
name: contract-clause-auditor
description: "Reviews lease and contract agreements for mining-specific risk clauses. Use when: (1) User provides mining lease, operating agreement, or contract text, (2) Analyzing force majeure, royalty, indemnity, or termination clauses, (3) User requests contract review with focus on specific clause types (e.g., 'review force majeure provisions'), (4) Evaluating mining industry agreements, mineral leases, joint venture agreements, or surface use agreements, (5) Identifying risks in existing or proposed contract language."
---

# Contract Clause Auditor

## Overview

Analyzes mining industry contracts, leases, and agreements with focus on high-risk provisions (force majeure, royalty calculations, indemnification, termination) and flags unfavorable or ambiguous terms based on industry standards.

## Workflow

### 1. Receive Contract Document
User provides:
- Full contract text
- Specific clauses for review
- Contract type (mineral lease, operating agreement, JV, surface use, etc.)

### 2. Identify Contract Type

**Common mining contracts**:
- Mineral lease (private)
- Federal mining claim/lease
- State mining lease
- Joint venture agreement
- Operating agreement
- Off-take agreement
- Surface use agreement
- EPC contract
- Royalty agreement

### 3. Locate and Extract Target Clauses

Priority review clauses:

#### Force Majeure
Search for: "force majeure", "act of God", "unavoidable delay", "excusable delay"

#### Royalty/Payment Terms
Search for: "royalty", "net smelter return", "NSR", "gross proceeds", "net proceeds", "minimum royalty"

#### Indemnification
Search for: "indemnify", "hold harmless", "defend"

#### Termination
Search for: "termination", "default", "cure period", "notice of breach"

#### Assignment
Search for: "assignment", "transfer", "change of control"

#### Environmental Liabilities
Search for: "reclamation", "closure", "environmental compliance", "CERCLA"

### 4. Analyze Each Clause Against Industry Standards

For each flagged provision, output:

```markdown
### [Clause Type]: [Brief Description]

**Contract Language** (Section X.X):
> [Exact quoted text]

**Risk Level**: 🔴 High / 🟡 Medium / 🟢 Low

**Analysis**:
[What the clause does]
[Why it's problematic or acceptable]
[How it compares to industry standard]

**Specific Risks**:
- [Concrete risk 1]
- [Concrete risk 2]

**Recommended Revision**:
> [Suggested alternative language]

**Rationale**: [Why this language is better]
```

## Standard Clause Analysis Templates

### Force Majeure

#### Red Flags 🔴
- ❌ No force majeure clause at all
- ❌ Extremely narrow definition (only "acts of God")
- ❌ Excludes labor disputes or permitting delays
- ❌ Requires payment during force majeure periods
- ❌ No suspension of obligations during force majeure
- ❌ Short notice requirements (< 5 days)

#### Industry Standard 🟢
- ✅ Broad definition including: acts of God, labor disputes, government action, permitting delays, strikes, pandemic, war
- ✅ Suspends performance obligations during event
- ✅ Suspends payment obligations proportionally
- ✅ Reasonable notice requirement (10-30 days)
- ✅ Duty to mitigate clearly defined
- ✅ Right to terminate if extends beyond 6-12 months

#### Model Language
```
Force majeure includes: acts of God, war, terrorism, insurrection, pandemic, labor
disputes, delays in obtaining or maintaining permits or approvals from governmental
authorities, fire, flood, earthquake, or other natural disasters, provided that
the affected party: (a) provides written notice within 15 days, (b) exercises
reasonable efforts to mitigate, and (c) resumes performance when able. Neither
party shall be liable for failure to perform during force majeure. If force majeure
continues for more than 180 days, either party may terminate upon 30 days' notice.
```

### Royalty Clauses

#### Red Flags 🔴
- ❌ "Gross proceeds" with no deductions allowed
- ❌ Vague definition of "net smelter return"
- ❌ No allowance for treatment/refining costs
- ❌ Minimum royalty with no force majeure relief
- ❌ Royalty on waste rock or non-commercial material
- ❌ Audit rights favor lessor excessively

#### Industry Standard 🟢
- ✅ Clear NSR definition with standard deductions (transportation, smelting, refining)
- ✅ Minimum royalty suspended during force majeure
- ✅ Advance royalty creditable against production royalty
- ✅ Reasonable audit rights (1x per year, CPA, business hours)
- ✅ Royalty applies only to commercial production

#### Risk Analysis Example
```markdown
### Royalty Calculation: Net Smelter Return

**Contract Language** (Section 4.2):
> "Lessee shall pay Lessor a royalty of 3% of gross proceeds from sale of minerals"

**Risk Level**: 🔴 High

**Analysis**:
"Gross proceeds" provides no deduction for transportation, treatment, smelting,
or refining costs. This could result in effective royalty rate of 5-8% when costs
are factored in. Industry standard is Net Smelter Return (NSR) which allows
deduction of post-mining costs.

**Specific Risks**:
- No deduction for $200-500/ton smelting costs
- No deduction for transportation to smelter (potentially $50-100/ton)
- Royalty owed even if net economics are negative
- Makes marginal ore zones uneconomic to mine

**Recommended Revision**:
> "Lessee shall pay Lessor a royalty of 3% of Net Smelter Return. NSR means
> gross proceeds from sale of mineral products, less: (a) transportation costs
> from mine to buyer, (b) smelting, milling, and refining charges, (c) penalties
> and treatment charges, and (d) insurance costs."

**Rationale**: Aligns royalty with actual net value received, standard in mining industry.
```

### Indemnification Clauses

#### Red Flags 🔴
- ❌ One-way indemnification (you indemnify, they don't)
- ❌ Indemnity for lessor's own negligence
- ❌ No cap on indemnity exposure
- ❌ No insurance requirements to back indemnity
- ❌ Indemnity survives termination indefinitely
- ❌ Includes consequential damages

#### Industry Standard 🟢
- ✅ Mutual indemnification
- ✅ Each party indemnifies for its own negligence
- ✅ Indemnity backed by insurance requirements
- ✅ Reasonable survival period (2-7 years post-termination)
- ✅ Excludes consequential damages

### Termination Clauses

#### Red Flags 🔴
- ❌ Termination for convenience by lessor only
- ❌ No cure period for defaults
- ❌ Short cure period (< 30 days)
- ❌ Automatic termination without notice
- ❌ Forfeiture of improvements upon termination
- ❌ No right to remove equipment

#### Industry Standard 🟢
- ✅ 30-60 day cure period for monetary defaults
- ✅ 60-90 day cure period for non-monetary defaults
- ✅ Written notice required
- ✅ Right to remove equipment within reasonable time (90-180 days)
- ✅ Credit for reclamation work performed

## Output Format

```markdown
# Contract Audit: [Contract Name/Type]

## Executive Summary
**Overall Risk Level**: 🔴 High / 🟡 Medium / 🟢 Low
**Critical Issues**: [Number] high-risk provisions identified
**Recommended Action**: [Renegotiate / Accept with modifications / Acceptable as-is]

## High-Risk Provisions (🔴)
[Detailed analysis of each]

## Medium-Risk Provisions (🟡)
[Detailed analysis of each]

## Acceptable Provisions (🟢)
[Brief note on favorable terms]

## Missing Provisions
- [ ] Force majeure clause
- [ ] Dispute resolution
- [ ] Insurance requirements
- [Other missing protections]

## Recommended Revisions Summary
1. [Most critical change]
2. [Second priority]
3. [Third priority]

## Industry Comparison
This contract is [more/less/equally] favorable compared to standard [contract type]
in the [hard rock/coal/industrial minerals] mining sector.
```

## Special Considerations

### Federal vs. Private Leases
**Federal leases** (BLM, USFS):
- Non-negotiable terms
- Focus on compliance analysis, not revision
- Regulatory obligations overlay contract

**Private leases**:
- Fully negotiable
- Focus on risk allocation and revision recommendations

### Mineral-Specific Terms

**Hard rock mining** (gold, copper, etc.):
- NSR royalties standard (2-5%)
- Long-term leases (20+ years)
- Exploration vs. production phases

**Coal**:
- Tonnage-based royalties
- Shorter lease terms
- Surface vs. underground rights

**Industrial minerals** (sand, gravel, limestone):
- Per-ton or per-acre royalties
- Shorter-term agreements
- Higher likelihood of surface use conflicts

## Verification Steps

Before completing audit:
- [ ] All key clause types reviewed
- [ ] Specific risks identified for each red/yellow flag
- [ ] Recommended language provided for high-risk items
- [ ] Industry context provided
- [ ] Missing provisions noted
- [ ] Risk levels assigned consistently

Focus on practical business risks, not abstract legal theory. Mining operators need to know: "What could go wrong, how likely, and how do we fix it?"
