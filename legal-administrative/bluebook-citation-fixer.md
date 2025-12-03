---
name: bluebook-citation-fixer
description: "Converts messy legal citations into perfect Bluebook (21st ed.) format. Use when: (1) User provides citations needing Bluebook formatting, (2) Working on legal briefs, memoranda, or law review articles, (3) User requests 'Bluebook this' or 'fix these citations', (4) Processing bibliographies or reference lists for legal documents, (5) Converting citations from other formats (e.g., Westlaw, Lexis short forms) to proper Bluebook."
---

# Bluebook Citation Fixer

## Overview

Transforms messy, incomplete, or improperly formatted legal citations into strict Bluebook (21st Edition) format.

## Workflow

### 1. Input Processing
Accept citations in any format:
- Westlaw/Lexis citations
- Partial information (case name only, etc.)
- Mixed formats
- Plain text descriptions ("the Supreme Court case about abortion from 1973")

### 2. Identify Citation Type
Determine source type:
- Cases (federal, state, administrative)
- Statutes (U.S.C., C.F.R., state codes)
- Constitutions
- Legislative materials
- Secondary sources (law review, treatises, Restatements)
- Books and periodicals
- Internet sources

### 3. Apply Bluebook Rules

#### Cases
```
[Case Name], [Volume] [Reporter] [Page], [Pinpoint] ([Court] [Year]).

Examples:
Brown v. Board of Educ., 347 U.S. 483, 495 (1954).
Chevron U.S.A. Inc. v. Nat. Res. Def. Council, Inc., 467 U.S. 837 (1984).
United States v. Smith, 123 F.3d 456, 460 (9th Cir. 2020).
```

**Case name rules**:
- Italicize or underline
- Use "v." not "vs."
- Abbreviate party names per Table T6 (Corp., Inc., Ass'n, etc.)
- Drop "The" as first word
- Use "United States" not "U.S." in case names

#### Statutes
```
[Title] U.S.C. § [Section] ([Year]).

Examples:
42 U.S.C. § 1983 (2018).
National Environmental Policy Act, 42 U.S.C. §§ 4321–4370h (2018).
```

#### Regulations
```
[Title] C.F.R. § [Section] ([Year]).

Example:
40 C.F.R. § 1508.27 (2021).
```

#### Law Review Articles
```
[Author], [Title], [Volume] [Journal] [Page] ([Year]).

Example:
Richard J. Lazarus, The Greening of America and the Graying of United States Environmental Law, 20 Va. Envtl. L.J. 75 (2001).
```

### 4. Handle Special Cases

#### Unpublished Opinions
```
Case Name, No. [Docket No.], [Year] WL [Number], at *[Page] ([Court] [Date]).

Example:
Smith v. Jones, No. 20-1234, 2021 WL 123456, at *3 (D. Minn. Jan. 15, 2021).
```

#### Short Forms
After full citation, use appropriate short form:
- **Id.** - when citing the immediately preceding authority
- **[Case Name], [Volume] [Reporter] at [Pinpoint]** - when citing non-immediately preceding case
- **[Party Name], [Volume] [Reporter] at [Pinpoint]** - one-party short form

```
First cite: Brown v. Board of Educ., 347 U.S. 483, 495 (1954).
Next cite (immediately following): Id. at 496.
Later cite: Brown, 347 U.S. at 497.
```

#### Signals
Common citation signals (italicized):
- *See* - cited authority supports proposition
- *See also* - additional support
- *Cf.* - comparison
- *But see* - contrary authority
- *See generally* - background material

### 5. Output Format

Return citations as:
```markdown
## Corrected Citations

**Original**: [User's messy citation]
**Bluebook**: [Proper citation]

**Original**: [Next citation]
**Bluebook**: [Proper citation]
```

## Common Errors to Fix

| Error | Correction |
|-------|-----------|
| U.S. v. Smith | United States v. Smith |
| Brown vs. Board of Education | Brown v. Board of Educ. |
| 42 USC 1983 | 42 U.S.C. § 1983 |
| F.3d without volume | [Must have volume number] |
| Missing year | (Add year in parentheses) |
| "at" before first page | Remove "at" (only use for pinpoint) |
| Wrong abbreviations | Apply Table T6, T10, T13 |

## Key Abbreviation Tables

### Court Abbreviations (Table T1)
- U.S. Supreme Court: [Volume] U.S. [Page] (no court abbrev.)
- Federal Circuit Courts: F., F.2d, F.3d, F.4th (with circuit: 9th Cir.)
- Federal District Courts: F. Supp., F. Supp. 2d, F. Supp. 3d (with district: D. Minn.)

### Common Party Abbreviations (Table T6)
- Administrator → Admin.
- Association → Ass'n
- Brothers → Bros.
- Company → Co.
- Corporation → Corp.
- Department → Dep't
- Incorporated → Inc.
- Limited → Ltd.
- National → Nat'l
- Secretary → Sec'y

### Month Abbreviations (Table T12)
- January → Jan.
- February → Feb.
- August → Aug.
- September → Sept.
- October → Oct.
- November → Nov.
- December → Dec.

## Verification Checklist

Before outputting, verify:
- [ ] Proper italicization/underlining
- [ ] Correct reporter abbreviation
- [ ] Volume and page numbers present
- [ ] Pinpoint citation uses "at" if after first page
- [ ] Court and year in parentheses
- [ ] Party names properly abbreviated
- [ ] Section symbol (§) used for statutes/regulations
- [ ] Proper spacing and punctuation

## When Information is Missing

If user provides incomplete information:
1. **Request clarification**: "I need the [volume/year/court] to complete this citation."
2. **Provide template**: "The format should be: [show template with blanks]"
3. **Offer alternatives**: "Is this the case you mean: [suggest likely candidate]?"

Do not fabricate missing information.
