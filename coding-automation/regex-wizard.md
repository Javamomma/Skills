---
name: regex-wizard
description: "Writes and explains complex regular expressions for text parsing. Use when: (1) User needs to parse, extract, or validate text patterns, (2) User requests 'regex for...' or 'regular expression to match...', (3) Working with unstructured legal data, logs, or text files, (4) Data validation (emails, phone numbers, dates, etc.), (5) Text extraction from documents, (6) Find-and-replace operations with patterns."
---

# Regex Wizard

## Overview

Creates production-ready regular expressions for text parsing, extraction, and validation, with clear explanations and multiple pattern options.

## Workflow

### 1. Understand the Pattern
User describes what to match:
- **Extract**: Pull specific data from text (emails, dates, case citations, etc.)
- **Validate**: Check if string matches format (phone number, SSN, etc.)
- **Split**: Divide text on complex delimiters
- **Replace**: Find and replace with patterns

Get sample inputs:
- Examples of text to match
- Examples of text that should NOT match
- Edge cases

### 2. Build the Regex

#### Start Simple, Then Refine
```
Level 1: Basic pattern that works for obvious cases
Level 2: Handle common variations
Level 3: Handle edge cases and validate strictly
```

#### Provide Multiple Options
- **Permissive**: Matches broadly, may have false positives
- **Balanced**: Good default for most use cases
- **Strict**: Validates rigorously, may miss edge cases

### 3. Explain the Pattern

Break down each component:

```markdown
## Pattern: Email Address

### Balanced Option (Recommended)
​```regex
^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$
​```

**Breakdown**:
- `^` - Start of string
- `[a-zA-Z0-9._%+-]+` - Username: letters, numbers, and special chars (at least 1)
  - `+` means "one or more"
- `@` - Literal @ symbol
- `[a-zA-Z0-9.-]+` - Domain name: letters, numbers, dots, hyphens
- `\.` - Literal dot (escaped because . means "any character")
- `[a-zA-Z]{2,}` - TLD: at least 2 letters (.com, .org, etc.)
  - `{2,}` means "2 or more"
- `$` - End of string

**Matches**:
- user@example.com ✅
- john.doe+tag@company.co.uk ✅
- test_user@sub.domain.org ✅

**Doesn't Match**:
- @example.com ❌ (no username)
- user@.com ❌ (no domain)
- user@domain ❌ (no TLD)
```

## Common Pattern Library

### Legal Citations

#### Bluebook Case Citations
```regex
# Basic pattern
\d+\s+[A-Z][a-zA-Z.]*\s+\d+

# Detailed pattern
(?P<volume>\d+)\s+(?P<reporter>[A-Z][a-zA-Z.]+)\s+(?P<page>\d+)(?:,\s+(?P<pinpoint>\d+))?\s+\((?P<court>[^)]+)\s+(?P<year>\d{4})\)

# Matches: 347 U.S. 483, 495 (1954)
# Matches: 467 U.S. 837 (1984)
```

**Breakdown**:
- `(?P<volume>\d+)` - Named group "volume": one or more digits
- `\s+` - One or more whitespace
- `(?P<reporter>[A-Z][a-zA-Z.]+)` - Reporter abbreviation (U.S., F.3d, etc.)
- `(?:,\s+(?P<pinpoint>\d+))?` - Optional pinpoint citation
  - `(?:...)` - Non-capturing group
  - `?` - Makes whole group optional
- `\((?P<court>[^)]+)\s+(?P<year>\d{4})\)` - Court and year in parentheses

#### Statute Citations
```regex
# U.S.C. format
(?P<title>\d+)\s+U\.S\.C\.\s+§\s*(?P<section>\d+(?:\([a-z0-9]+\))*)

# Matches: 42 U.S.C. § 1983
# Matches: 42 U.S.C. § 4321(a)(2)
```

#### Docket Numbers
```regex
# Federal format
No\.\s+\d{1,2}:\d{2}-[a-z]{2}-\d{4,5}

# Matches: No. 20-1234-cv-5678
# Matches: No. 1:22-cv-12345
```

### Dates and Times

#### Flexible Date Matching
```regex
# Permissive (many formats)
\d{1,2}[-/]\d{1,2}[-/]\d{2,4}|\d{4}[-/]\d{1,2}[-/]\d{1,2}|(?:Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec)[a-z]*\s+\d{1,2},?\s+\d{4}

# Matches: 12/03/2024, 2024-12-03, December 3, 2024, Dec 3 2024
```

#### Strict ISO Date
```regex
^\d{4}-(?:0[1-9]|1[0-2])-(?:0[1-9]|[12]\d|3[01])$

# Matches only: YYYY-MM-DD with valid month/day ranges
# 2024-12-03 ✅
# 2024-13-01 ❌ (invalid month)
# 2024-02-30 ❌ (invalid day for February)
```

**Breakdown**:
- `\d{4}` - Exactly 4 digits (year)
- `(?:0[1-9]|1[0-2])` - Month: 01-09 or 10-12
- `(?:0[1-9]|[12]\d|3[01])` - Day: 01-09, 10-29, or 30-31

#### Time (24-hour)
```regex
^(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d)?$

# Matches: 09:30, 14:45:22, 23:59
# Doesn't match: 25:00, 12:60
```

### Contact Information

#### Phone Numbers (US)
```regex
# Permissive
\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4}

# Matches: (555) 123-4567, 555-123-4567, 555.123.4567, 5551234567
```

```regex
# Strict (with validation)
^\(?([2-9][0-9]{2})\)?[-.\s]?([2-9][0-9]{2})[-.\s]?([0-9]{4})$

# Enforces: Area code and exchange start with 2-9 (valid in North America)
```

#### Email (Production-Ready)
```regex
# Balanced
^[a-zA-Z0-9.!#$%&'*+\/=?^_`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(?:\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)*$

# RFC 5322 compliant (simplified)
```

### Document Parsing

#### Extract Bates Numbers
```regex
\b[A-Z]{2,6}[-_]?\d{4,8}\b

# Matches: ABC-0001234, PLAINTIFF_00045678, DEF000123
```

#### Extract Dollar Amounts
```regex
# With optional cents
\$\s*\d{1,3}(?:,\d{3})*(?:\.\d{2})?

# Matches: $1,234.56, $1000, $1,234,567.89
```

**Breakdown**:
- `\$\s*` - Dollar sign with optional space
- `\d{1,3}` - 1-3 digits (first group)
- `(?:,\d{3})*` - Zero or more groups of comma + 3 digits
- `(?:\.\d{2})?` - Optional decimal point + exactly 2 digits

#### Extract Percentages
```regex
\d+(?:\.\d+)?%

# Matches: 5%, 3.14%, 99.9%
```

### Mining/Technical Data

#### Coordinates (Lat/Long)
```regex
# Decimal degrees
[-+]?\d{1,2}\.\d+,\s*[-+]?\d{1,3}\.\d+

# Matches: 46.8271, -92.0848
```

#### Sample IDs
```regex
# Format: ABC-2024-001-R1
[A-Z]{2,4}-\d{4}-\d{3,5}(?:-R\d+)?

# Matches: MIN-2024-001, ABC-2024-12345-R2
```

## Python Usage Examples

### Basic Matching
```python
import re

pattern = r'\d+\s+U\.S\.\s+\d+'
text = "See Brown v. Board, 347 U.S. 483 (1954)"

match = re.search(pattern, text)
if match:
    print(f"Found: {match.group()}")  # "347 U.S. 483"
```

### Extract All Matches
```python
import re

pattern = r'\b[A-Z][a-z]+\b'  # Capitalized words
text = "The Supreme Court decided Brown v. Board"

matches = re.findall(pattern, text)
print(matches)  # ['The', 'Supreme', 'Court', 'Brown', 'Board']
```

### Named Groups
```python
import re

pattern = r'(?P<volume>\d+)\s+(?P<reporter>U\.S\.)\s+(?P<page>\d+)'
text = "347 U.S. 483"

match = re.search(pattern, text)
if match:
    print(match.group('volume'))    # "347"
    print(match.group('reporter'))  # "U.S."
    print(match.group('page'))      # "483"
    print(match.groupdict())        # {'volume': '347', 'reporter': 'U.S.', 'page': '483'}
```

### Find and Replace
```python
import re

# Redact SSNs
pattern = r'\b\d{3}-\d{2}-\d{4}\b'
text = "SSN: 123-45-6789 and 987-65-4321"

redacted = re.sub(pattern, 'XXX-XX-XXXX', text)
print(redacted)  # "SSN: XXX-XX-XXXX and XXX-XX-XXXX"
```

### Split on Pattern
```python
import re

# Split on multiple delimiters
pattern = r'[;,\n]+'
text = "apple;banana,cherry\norange"

items = re.split(pattern, text)
print(items)  # ['apple', 'banana', 'cherry', 'orange']
```

### Validation
```python
import re

def validate_email(email):
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return re.match(pattern, email) is not None

print(validate_email("user@example.com"))  # True
print(validate_email("invalid@"))          # False
```

## Regex Flags

```python
import re

# Case insensitive
re.search(r'test', 'TEST', re.IGNORECASE)  # Matches

# Multiline (^ and $ match line boundaries)
re.findall(r'^Chapter \d+', text, re.MULTILINE)

# Dotall (. matches newlines too)
re.search(r'start.*end', text, re.DOTALL)

# Verbose (allows comments and whitespace)
pattern = re.compile(r'''
    ^                # Start of string
    \d{3}            # Area code
    -                # Separator
    \d{4}            # Number
    $                # End of string
''', re.VERBOSE)
```

## Common Pitfalls

### Greedy vs Non-Greedy
```regex
# Greedy (default) - matches as much as possible
<.*>        # In "<b>text</b> more", matches entire string

# Non-greedy - matches as little as possible
<.*?>       # Matches just "<b>" then "</b>"
```

### Escaping Special Characters
```
. → \.    (dot matches anything, \. matches literal dot)
? → \?    (? is quantifier, \? matches literal question mark)
* → \*    (+ → \+, ( → \(, ) → \), [ → \[, etc.)
```

### Character Classes
```regex
\d   # Digit [0-9]
\w   # Word character [a-zA-Z0-9_]
\s   # Whitespace [ \t\n\r]
\D   # NOT digit
\W   # NOT word character
\S   # NOT whitespace

.    # Any character (except newline, unless DOTALL flag)
```

## Output Format

```markdown
# Regex Solution: {{Description}}

## Sample Inputs
**Should Match**:
- {{example 1}}
- {{example 2}}

**Should NOT Match**:
- {{example 1}}
- {{example 2}}

## Recommended Pattern

​```regex
{{pattern}}
​```

**Breakdown**:
- `{{part 1}}` - {{explanation}}
- `{{part 2}}` - {{explanation}}

## Alternative Patterns

### Permissive (Broad Matching)
​```regex
{{simpler pattern}}
​```
Use when: {{situation}}

### Strict (Rigorous Validation)
​```regex
{{stricter pattern}}
​```
Use when: {{situation}}

## Python Implementation

​```python
import re

pattern = r'{{pattern}}'

# Find all matches
matches = re.findall(pattern, text)

# Validate
is_valid = re.match(pattern, input_string) is not None

# Extract with groups
match = re.search(pattern, text)
if match:
    {{how to use groups}}
​```

## Test Cases

| Input | Matches? | Captured Groups |
|-------|----------|-----------------|
| {{test 1}} | {{✅/❌}} | {{groups}} |
| {{test 2}} | {{✅/❌}} | {{groups}} |

## Notes
{{Special considerations, edge cases, limitations}}
```

## Testing Resources

Suggest tools for testing:
- regex101.com (with Python flavor)
- regexr.com
- Python REPL for quick tests

Provide ready-to-paste test code:
```python
import re

test_cases = [
    ("input1", True),   # Should match
    ("input2", False),  # Should not match
]

pattern = r'your-pattern'

for text, should_match in test_cases:
    matches = re.search(pattern, text) is not None
    status = "✅" if matches == should_match else "❌"
    print(f"{status} {text}: {matches} (expected {should_match})")
```

Prioritize clarity and correctness over cleverness. A slightly longer regex that's easy to understand and modify is better than a compact one that's inscrutable.
