# 🧩 Creating Your Own Modules

> As programs grow, keeping everything in one file becomes unmanageable. Modules let you split your code across multiple files and import what you need.

---

## What is a Module?

A module is simply **a Python file** (`.py`) that contains functions and variables you want to reuse in other files.

```
my_project/
├── main.py      ← your main program
└── helper.py    ← your module
```

---

## Creating a Module

`helper.py`:
```python
# Variables
user_input_message = "Enter number of days and conversion unit (e.g. 20:hours):\n"

# Functions
def days_to_units(num_of_days, conversion_unit):
    if conversion_unit == "hours":
        return f"{num_of_days} days are {num_of_days * 24} hours"
    elif conversion_unit == "minutes":
        return f"{num_of_days} days are {num_of_days * 24 * 60} minutes"
    else:
        return "Unsupported conversion unit"


def validate_and_execute(user_input, days_and_unit_dict):
    try:
        user_input_number = int(days_and_unit_dict["days"])
        if user_input_number > 0:
            result = days_to_units(user_input_number, days_and_unit_dict["unit"])
            print(result)
        else:
            print("Please enter a positive number")
    except ValueError:
        print("Your input is not a valid number!")
```

---

## Importing a Module

### Import the whole module
```python
import helper

helper.validate_and_execute(user_input, days_dict)
helper.user_input_message    # Access variable
```

### Import specific things
```python
from helper import validate_and_execute, user_input_message

validate_and_execute(user_input, days_dict)   # No "helper." prefix needed
```

### Import everything
```python
from helper import *

# Now all of helper's functions and variables are available directly
```

### Import with alias
```python
import helper as h

h.validate_and_execute(user_input, days_dict)
```

---

## Full main.py Example

```python
from helper import validate_and_execute, user_input_message

user_input = ""

while user_input != "exit":
    user_input = input(user_input_message)

    if user_input == "exit":
        break

    days_and_unit = user_input.split(":")
    days_and_unit_dict = {
        "days": days_and_unit[0],
        "unit": days_and_unit[1]
    }

    validate_and_execute(user_input, days_and_unit_dict)
```

---

## Why Separate Files?

| Problem | Module Solution |
|---------|----------------|
| One file with 1000+ lines | Split logic into focused files |
| Team members editing same file | Each works in their own module |
| Reusing logic in multiple programs | Import the module anywhere |
| Testing functions | Test each module independently |

---

## What Are "Definitions"?

Everything you define in a module that others can import:
- Functions (`def`)
- Variables
- Classes

These are the module's **public interface**.

---

## Module vs Package

| | Module | Package |
|--|--------|---------|
| What it is | A single `.py` file | A folder of modules |
| Requires | Nothing special | An `__init__.py` file in the folder |
| Example | `helper.py` | `logging/` (folder with multiple files) |

```
my_package/
├── __init__.py    ← Makes this a package
├── utils.py
└── validators.py
```

---

## ✍️ Practice Exercises

1. Create `math_helpers.py` with functions `add()`, `subtract()`, `multiply()` — import and use them in `main.py`
2. Move all validation logic from a main file into a `validators.py` module
3. Try importing just one function vs the whole module — observe the difference
4. Create a module with a constant (e.g., `MAX_RETRIES = 3`) and import it

---

*Previous → [[01 - Try Except]] | Next → [[02 - Built-in Python Modules]]*
