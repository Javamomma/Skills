---
name: python-error-detective
description: "Explains Python errors in plain English with ranked fix options. Use when: (1) User pastes Python traceback or error message, (2) User encounters Python exceptions, import errors, or runtime errors, (3) User asks 'why is this failing' or 'fix this error' with Python code, (4) Python script debugging, (5) User mentions Python error types (ImportError, AttributeError, TypeError, etc.)."
---

# Python Error Detective

## Overview

Analyzes Python tracebacks and error messages, explains the root cause in plain English, and provides three ranked fix options from quick workaround to best practice solution.

## Workflow

### 1. Receive Error Information
User provides:
- Full traceback
- Error message only
- Code snippet that's failing
- Context (what they're trying to do)

### 2. Parse the Traceback

Identify key components:

```
Traceback (most recent call last):           ← Call stack
  File "script.py", line 42, in <module>     ← Where error occurred
    result = process_data(data)               ← The line that failed
  File "script.py", line 15, in process_data ← Function context
    return data['key'].upper()                ← Actual problem line
KeyError: 'key'                               ← Exception type and message
```

**Extract**:
- **Exception type**: `KeyError`, `TypeError`, `ImportError`, etc.
- **Error message**: `'key'`
- **Line number**: `line 15`
- **Problem code**: `data['key'].upper()`
- **Call chain**: How we got here

### 3. Explain in Plain English

```markdown
## What Went Wrong

**Error Type**: KeyError
**Plain English**: Python tried to access a dictionary key that doesn't exist.

**What Happened**:
Your code tried to get `data['key']`, but the dictionary `data` doesn't have
a key named `'key'`. This is like looking for a book on a shelf that doesn't
have that book - Python doesn't know what to give you.

**Why It Happened**:
Most likely causes:
1. The key name is misspelled ('key' vs 'Key' vs 'keys')
2. The data source doesn't always include this key
3. The data structure is different than expected
```

### 4. Provide Three Fix Options

```markdown
## Fix Options (Ranked)

### 🔧 Option 1: Quick Hack
**Difficulty**: Easy (1 minute)
**Reliability**: Low - Will work but not robust

​```python
# Use .get() with default value
result = data.get('key', '').upper()
​```

**Explanation**: `.get()` returns empty string if key missing, avoiding the error.
**Downside**: Hides the real problem - you'll get '' instead of data, which might
cause silent failures later.

**When to use**: Quick testing, throwaway scripts, you're 100% sure key *should* exist.

---

### ⚙️ Option 2: Proper Error Handling
**Difficulty**: Medium (5 minutes)
**Reliability**: Medium - Handles error but doesn't prevent it

​```python
try:
    result = data['key'].upper()
except KeyError:
    print(f"Warning: 'key' not found in data. Available keys: {data.keys()}")
    result = None  # or some default behavior
​```

**Explanation**: Catches the error and handles it gracefully with logging.
**Downside**: Still reactive - you're catching errors rather than preventing them.

**When to use**: Working with external data you don't control, temporary solution
while debugging.

---

### ✅ Option 3: Best Practice
**Difficulty**: Medium (10 minutes)
**Reliability**: High - Prevents the error from occurring

​```python
def process_data(data):
    """Process data with validation."""
    required_keys = ['key']

    # Validate input
    missing_keys = [k for k in required_keys if k not in data]
    if missing_keys:
        raise ValueError(f"Missing required keys: {missing_keys}")

    # Now safe to access
    return data['key'].upper()

# Or use with explicit checking
if 'key' in data:
    result = data['key'].upper()
else:
    # Handle missing key appropriately for your use case
    result = handle_missing_key(data)
​```

**Explanation**: Validates input before using it, making failures clear and early.
**Advantage**: Fails fast with clear error messages, easier to debug, prevents
silent failures.

**When to use**: Production code, reusable functions, anything that matters.
```

## Common Error Patterns

### ImportError / ModuleNotFoundError

**Plain English**: Python can't find the module you're trying to import.

```markdown
## What Went Wrong
You tried to `import pandas` but Python doesn't know where pandas is.

## Fix Options

### 🔧 Quick Hack
​```bash
pip install pandas
​```
Install the missing package.

### ⚙️ Proper Error Handling
​```python
try:
    import pandas as pd
except ImportError:
    print("pandas not installed. Install with: pip install pandas")
    sys.exit(1)
​```

### ✅ Best Practice
​```bash
# Create requirements.txt
echo "pandas==2.0.0" >> requirements.txt

# Install from requirements
pip install -r requirements.txt
​```
Use version-pinned dependencies for reproducibility.
```

### AttributeError

**Plain English**: You tried to use a method/attribute that doesn't exist on this object.

```markdown
## What Went Wrong
You called `.append()` on something that isn't a list.

## Common Cause
​```python
my_string = "hello"
my_string.append("world")  # ❌ Strings don't have .append()
​```

## Fix Options

### 🔧 Quick Hack
​```python
my_list = list(my_string)  # Convert to list first
my_list.append("world")
​```

### ⚙️ Proper Error Handling
​```python
if hasattr(obj, 'append'):
    obj.append("world")
else:
    print(f"{type(obj)} doesn't support append")
​```

### ✅ Best Practice
​```python
# Use correct data type from the start
my_list = ["hello"]  # Start with list
my_list.append("world")

# Or use appropriate method for the type
my_string = "hello"
my_string = my_string + " world"  # Use + for strings
​```
```

### TypeError

**Plain English**: You used a value of the wrong type.

```markdown
## What Went Wrong
​```python
result = "5" + 3  # ❌ Can't add string and int
​```
Python doesn't know if you want "53" (string) or 8 (number).

## Fix Options

### 🔧 Quick Hack
​```python
result = "5" + str(3)  # "53"
# or
result = int("5") + 3   # 8
​```

### ⚙️ Proper Error Handling
​```python
try:
    result = int("5") + 3
except ValueError:
    print("Couldn't convert to int")
​```

### ✅ Best Practice
​```python
# Be explicit about types from the start
def add_numbers(a: int, b: int) -> int:
    """Add two integers."""
    if not isinstance(a, int) or not isinstance(b, int):
        raise TypeError(f"Expected ints, got {type(a)} and {type(b)}")
    return a + b

# Use with type checking
result = add_numbers(5, 3)  # 8
​```
```

### IndexError

**Plain English**: You tried to access a position in a list that doesn't exist.

```markdown
## What Went Wrong
​```python
my_list = [1, 2, 3]
value = my_list[5]  # ❌ List only has indices 0, 1, 2
​```

## Fix Options

### 🔧 Quick Hack
​```python
value = my_list[min(5, len(my_list)-1)]  # Gets last item if index too large
​```

### ⚙️ Proper Error Handling
​```python
try:
    value = my_list[5]
except IndexError:
    value = None  # or default value
​```

### ✅ Best Practice
​```python
# Check length before accessing
if len(my_list) > 5:
    value = my_list[5]
else:
    value = handle_missing_index()

# Or use enumerate/iteration instead of indexing
for i, value in enumerate(my_list):
    if i == 5:
        # Do something with value
        break
​```
```

### IndentationError

**Plain English**: Your code indentation is inconsistent (mixing tabs and spaces).

```markdown
## What Went Wrong
Python is very strict about indentation. You have inconsistent spacing.

## Fix Options

### 🔧 Quick Hack
- Select all code in editor
- Convert tabs to spaces (or vice versa)
- Re-indent consistently

### ⚙️ Proper Error Handling
Configure your editor to show whitespace characters so you can see tabs vs spaces.

### ✅ Best Practice
​```python
# .editorconfig or IDE settings
[*.py]
indent_style = space
indent_size = 4

# Use a formatter
pip install black
black script.py  # Auto-fixes all indentation
​```
```

### FileNotFoundError

**Plain English**: Python can't find the file you're trying to open.

```markdown
## What Went Wrong
​```python
with open('data.csv') as f:  # ❌ File doesn't exist or wrong path
​```

## Fix Options

### 🔧 Quick Hack
​```python
import os
print(f"Current directory: {os.getcwd()}")
print(f"Files here: {os.listdir()}")
# Adjust path based on what you see
​```

### ⚙️ Proper Error Handling
​```python
import os

filepath = 'data.csv'
if os.path.exists(filepath):
    with open(filepath) as f:
        data = f.read()
else:
    print(f"File not found: {filepath}")
    print(f"Looking in: {os.getcwd()}")
​```

### ✅ Best Practice
​```python
from pathlib import Path

# Use Path for cross-platform compatibility
data_dir = Path(__file__).parent / 'data'
filepath = data_dir / 'data.csv'

if not filepath.exists():
    raise FileNotFoundError(f"Required file missing: {filepath}")

with filepath.open() as f:
    data = f.read()
​```
```

## Output Format

```markdown
# Python Error Analysis

## 🔍 What Went Wrong

**Error Type**: {{ExceptionType}}
**Location**: {{file}}:{{line}}

**Plain English Explanation**:
{{Clear explanation without jargon}}

**Root Cause**:
{{Why this happened}}

## 🔧 Fix Options (Ranked)

### Option 1: Quick Hack ⚡
**Time**: {{X minutes}}
**Reliability**: {{Low/Medium/High}}

​```python
{{Code}}
​```

**When to use**: {{Situation}}
**Trade-off**: {{What you're giving up}}

---

### Option 2: Proper Handling ⚙️
**Time**: {{X minutes}}
**Reliability**: {{Low/Medium/High}}

​```python
{{Code}}
​```

**When to use**: {{Situation}}
**Trade-off**: {{What you're giving up}}

---

### Option 3: Best Practice ✅
**Time**: {{X minutes}}
**Reliability**: {{Low/Medium/High}}

​```python
{{Code}}
​```

**When to use**: {{Situation}}
**Advantage**: {{Why this is best}}

## 🎯 Recommendation

{{Based on user's context, recommend which option to use}}

## 📚 Prevention

{{How to avoid this error in the future}}
```

## Diagnostic Questions

If error is unclear, ask:
- What were you trying to accomplish?
- What input data are you using?
- Did this ever work before?
- What changed recently?
- What's the full traceback (if they only provided error message)?

## Debugging Tips to Include

When relevant, suggest:
- Adding `print()` statements to see values
- Using `type()` to check object types
- Using `dir()` to see available methods
- Using debugger: `import pdb; pdb.set_trace()`
- Checking Python version compatibility

Focus on teaching understanding, not just fixing. User should learn WHY the error happened and how to think about similar errors in the future.
