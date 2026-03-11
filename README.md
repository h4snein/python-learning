# 🐍 Python Learning Path — From Zero to Monster

> A structured, beginner-friendly training plan to take you from absolute zero to writing real Python programs. 

---

## 🗺️ How This Vault Is Organised

```
Python Learning/
├── README.md                        ← You are here (start here!)
├── 00 - Why Python/
│   └── Python Overview & Use Cases.md
├── 01 - Foundations/
│   ├── 01 - Data Types.md
│   ├── 02 - Variables.md
│   ├── 03 - String Formatting & f-strings.md
│   └── 04 - Built-in Functions.md
├── 02 - Functions/
│   ├── 01 - Defining & Calling Functions.md
│   ├── 02 - Parameters & Return Values.md
│   └── 03 - Variable Scope.md
├── 03 - Control Flow/
│   ├── 01 - Conditionals & Comparison Operators.md
│   ├── 02 - While Loops.md
│   └── 03 - For Loops.md
├── 04 - Data Structures/
│   ├── 01 - Lists.md
│   ├── 02 - Sets.md
│   └── 03 - Dictionaries.md
├── 05 - Error Handling/
│   └── 01 - Try Except.md
├── 06 - Modules & Packages/
│   ├── 01 - Creating Your Own Modules.md
│   ├── 02 - Built-in Python Modules.md
│   └── 03 - External Packages & pip.md
├── 07 - Object-Oriented Programming/
│   ├── 01 - Classes & Objects.md
│   └── 02 - Methods & Attributes.md
├── 08 - Projects/
│   ├── Project 01 - Days to Hours Calculator.md
│   ├── Project 02 - Goal Deadline Tracker.md
│   ├── Project 03 - Inventory Spreadsheet Analyser.md
│   └── Project 04 - GitLab API Client.md
└── 09 - What's Next/
    └── Python Roadmap & Career Paths.md
```

---

## 🎯 Learning Objectives

By the end of this training plan you will be able to:

- [ ] Explain what Python is and why it's so popular
- [ ] Work with all core Python data types
- [ ] Declare and use variables with clean naming conventions
- [ ] Format strings with f-strings
- [ ] Write, declare, and call functions with parameters and return values
- [ ] Understand variable scope (local vs global)
- [ ] Write conditional logic with if/elif/else
- [ ] Use while and for loops effectively
- [ ] Work with lists, sets, and dictionaries
- [ ] Handle errors gracefully with try/except
- [ ] Create and import your own modules
- [ ] Use Python's built-in modules (datetime, os, logging)
- [ ] Install and use external packages with pip
- [ ] Understand classes and objects (OOP basics)
- [ ] Build real-world projects from scratch

---

## 📅 Suggested Weekly Schedule

| Week | Focus Area | Folder |
|------|-----------|--------|
| Week 1 | Why Python + Data Types + Variables | `00` + `01` |
| Week 2 | String Formatting + Functions | `01` + `02` |
| Week 3 | Control Flow (if/elif/else + loops) | `03` |
| Week 4 | Data Structures (lists, sets, dicts) | `04` |
| Week 5 | Error Handling + Modules | `05` + `06` |
| Week 6 | OOP Basics (Classes & Objects) | `07` |
| Week 7 | Projects 01 & 02 | `08` |
| Week 8 | Projects 03 & 04 + Roadmap | `08` + `09` |

> 💡 **Tip:** 1 hour of hands-on coding = 5x the value of 1 hour of reading. Open PyCharm and type every example yourself.

---

## ⚡ Quick-Start (Day 1)

1. Install Python 3 from [python.org](https://python.org)
2. Install PyCharm Community (free) from [jetbrains.com/pycharm](https://jetbrains.com/pycharm)
3. Create a new project and open `main.py`
4. Type this and click Run (▶):

```python
print("Hello, Python world!")
print(2 + 2)
print(20 * 24 * 60)  # minutes in 20 days
```

5. You just ran Python. Welcome. 🎉

---

## 🔑 Core Concepts Cheatsheet

### Data Types
| Type | Example | Notes |
|------|---------|-------|
| `str` | `"Hello"` / `'Hi'` | Text in single or double quotes |
| `int` | `42`, `-7`, `0` | Whole numbers |
| `float` | `3.14`, `19.99` | Decimal numbers |
| `bool` | `True`, `False` | Capital T and F! |
| `list` | `[1, 2, 3]` | Ordered, allows duplicates |
| `set` | `{1, 2, 3}` | Unordered, no duplicates |
| `dict` | `{"key": "value"}` | Key-value pairs |

### Variables
```python
calculation_to_seconds = 24 * 60 * 60  # snake_case is standard in Python
name_of_unit = "seconds"
```

### Functions
```python
def days_to_units(num_of_days, conversion_unit):
    if conversion_unit == "hours":
        return f"{num_of_days} days are {num_of_days * 24} hours"
    elif conversion_unit == "minutes":
        return f"{num_of_days} days are {num_of_days * 24 * 60} minutes"
    else:
        return "Unsupported unit"

print(days_to_units(20, "hours"))
```

### Loops
```python
# for loop — iterate over a list
for day in [10, 20, 30]:
    print(f"{day} days = {day * 24} hours")

# while loop — run until condition is False
user_input = ""
while user_input != "exit":
    user_input = input("Enter days (or 'exit'): ")
```

### Error Handling
```python
try:
    user_input_number = int(user_input)
except ValueError:
    print("Your input is not a valid number!")
```

---

## 📁 Folder Descriptions

### `00 - Why Python`
The "why" before the "how". Python's strengths, flexibility, and the industries it powers. Understand what you're signing up for.

### `01 - Foundations`
The building blocks: every data type, how variables work, f-strings, and Python's built-in functions like `print()`, `input()`, `int()`, `type()`.

### `02 - Functions`
Write your own reusable logic. Learn parameters, return values, and the crucial concept of variable scope.

### `03 - Control Flow`
Teach your program to make decisions and repeat itself. If/elif/else + while loops + for loops.

### `04 - Data Structures`
Lists, sets, and dictionaries — the three workhorses of Python data handling. Real-world examples for each.

### `05 - Error Handling`
try/except makes your programs unbreakable. Never let bad user input crash your code again.

### `06 - Modules & Packages`
Structure your code across multiple files. Use Python's powerful built-in modules. Install external packages with pip.

### `07 - OOP`
Classes and objects — the final boss of fundamentals. Essential for understanding any real Python codebase.

### `08 - Projects`
Four real projects of increasing complexity. **Do not skip.** This is where learning becomes skill.

### `09 - What's Next`
Django, Flask, data science, machine learning, automation — the full Python ecosystem roadmap.

---

## 💬 Mantras to Code By

> *"Python's biggest advantages: it's easy to learn AND it's more powerful than most alternatives."*

> *"You don't need to be good at math to program. You need logical thinking."*

> *"In Python, a variable is just: name = value. No type declaration. No ceremony."*

> *"snake_case for everything in Python: variable_names, function_names, file_names."*

> *"Using variables isn't optional — it's how you write code that survives change."*

---

## 🔗 Resources

- [python.org](https://python.org) — Official Python downloads and docs
- [docs.python.org](https://docs.python.org/3/) — Complete Python 3 reference
- [PyPI — pypi.org](https://pypi.org) — The package index (find any library)
- [PyCharm Community](https://www.jetbrains.com/pycharm/) — Best free Python IDE
- [Real Python — realpython.com](https://realpython.com) — Excellent tutorials
- [Automate the Boring Stuff](https://automatetheboringstuff.com) — Free book, very practical

---

