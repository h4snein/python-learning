# 🏛️ Built-in Python Modules

> Python ships with dozens of ready-made modules. You don't need to install them — just import and use. They save you thousands of lines of code.

---

## What Are Built-in Modules?

When you install Python, you get a large library of pre-written modules called the **Python Standard Library**. These cover dates, file handling, math, logging, system operations, JSON, and much more.

You access them via `import module_name`.

---

## `datetime` — Working with Dates & Times

```python
from datetime import datetime

# Get today's date and time
today = datetime.today()
print(today)   # 2026-03-11 14:23:05.123456

# Create a specific date from a string
deadline = datetime.strptime("12.08.2026", "%d.%m.%Y")
print(deadline)   # 2026-08-12 00:00:00

# Date arithmetic
time_remaining = deadline - datetime.today()
print(time_remaining.days)          # 153 (days remaining)
print(time_remaining.total_seconds())  # 13,219,200.0

# Access components
print(today.day)     # 11
print(today.month)   # 3
print(today.year)    # 2026
```

### Date Format Codes
| Code | Meaning | Example |
|------|---------|---------|
| `%d` | Day (zero-padded) | `05` |
| `%m` | Month (zero-padded) | `03` |
| `%Y` | 4-digit year | `2026` |
| `%y` | 2-digit year | `26` |
| `%H` | Hour (24h) | `14` |
| `%M` | Minute | `23` |

---

## `os` — Operating System Interface

```python
import os

# Get OS name
print(os.name)          # 'posix' (Mac/Linux) or 'nt' (Windows)

# Current working directory
print(os.getcwd())      # /Users/alice/my_project

# List files in a directory
print(os.listdir("."))  # ['main.py', 'helper.py', 'inventory.xlsx']

# Check if file/folder exists
print(os.path.exists("inventory.xlsx"))   # True or False

# Create a directory
os.mkdir("output")

# Join paths (OS-independent)
filepath = os.path.join("data", "inventory.xlsx")  # "data/inventory.xlsx"
```

---

## `logging` — Proper Application Logging

Better than `print()` for real applications. Logs go to files, have severity levels, and can be filtered.

```python
import logging

# Basic setup
logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger(__name__)

logger.debug("Detailed debugging info")
logger.info("Something normal happened")
logger.warning("Something unexpected, but not breaking")
logger.error("An error occurred: invalid input")
logger.critical("System is about to crash!")
```

**Log Levels (low → high):**
`DEBUG` → `INFO` → `WARNING` → `ERROR` → `CRITICAL`

Only messages at or above the configured level are shown.

---

## `math` — Mathematical Functions

```python
import math

math.sqrt(16)       # 4.0
math.pi             # 3.14159...
math.floor(3.9)     # 3
math.ceil(3.1)      # 4
math.pow(2, 10)     # 1024.0
math.log(100, 10)   # 2.0
math.factorial(5)   # 120
```

---

## `random` — Random Numbers

```python
import random

random.random()           # Float between 0.0 and 1.0
random.randint(1, 10)     # Random int from 1 to 10 (inclusive)
random.choice([1, 2, 3])  # Random element from list
random.shuffle([1, 2, 3]) # Shuffle list in place
```

---

## `json` — JSON Data

```python
import json

# Python dict → JSON string
data = {"name": "Alice", "age": 28}
json_string = json.dumps(data)
# '{"name": "Alice", "age": 28}'

# JSON string → Python dict
parsed = json.loads('{"name": "Bob", "age": 30}')
# {"name": "Bob", "age": 30}

# Write JSON to file
with open("data.json", "w") as f:
    json.dump(data, f)

# Read JSON from file
with open("data.json", "r") as f:
    loaded = json.load(f)
```

---

## How to Find the Module File on Your Machine

In PyCharm, `Ctrl+Click` (or `Cmd+Click` on Mac) on a module name to jump to its source file. You'll see the actual Python code Python developers wrote for it — good for understanding how it works.

---

## How to Discover What a Module Offers

```python
import math
dir(math)    # List all functions and variables in the module
help(math)   # Full documentation in the console
```

---

## ✍️ Practice Exercises

1. Use `datetime` to calculate how many days until your next birthday
2. Use `os.listdir()` to print all files in your project folder
3. Use `logging` to replace 3 `print()` statements with proper log calls
4. Use `random.randint()` to build a number guessing game

---

*Previous → [[01 - Creating Your Own Modules]] | Next → [[03 - External Packages & pip]]*
