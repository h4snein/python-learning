# 🔧 Defining & Calling Functions

> Functions let you write a block of logic once and reuse it anywhere. They are the single most important concept for writing clean, maintainable code.

---

## The Problem Without Functions

```python
# Same logic repeated 4 times — nightmare to maintain
print(f"20 days are {20 * 24} hours")
print(f"35 days are {35 * 24} hours")
print(f"50 days are {50 * 24} hours")
print(f"110 days are {110 * 24} hours")
```

**Solution:** Write the logic once, call it as many times as you want.

---

## Defining a Function

```python
def function_name():
    # code block (indented)
    print("This runs every time the function is called")
```

**Anatomy:**
- `def` — keyword that tells Python "this is a function"
- `function_name` — your name (use snake_case)
- `()` — parentheses (parameters go here)
- `:` — colon ends the function definition line
- **Indentation** — everything indented below belongs to the function

---

## Calling a Function

Defining a function does NOT run it. You must **call** it:

```python
def greet():
    print("Hello!")
    print("Welcome to Python.")

# Nothing has run yet ↑

greet()    # NOW it runs
greet()    # Runs again
greet()    # And again
```

> PyCharm will show a **grey function name** and say "unused function" if you define it but never call it. This is your hint.

---

## Python's Style Guide: PEP 8

PyCharm will warn you with **yellow underlines** when your code style is off. Common rules:

```python
# ✅ Two blank lines before a function definition
x = 10
y = 20


def my_function():    # ← Two blank lines before this
    print("hello")


my_function()         # ← Two blank lines before this call too (at module level)
```

These aren't errors — your code runs fine without them. But they make code readable and are Python's official standard.

---

## Real Example: Days to Units

```python
calculation_to_units = 24
name_of_unit = "hours"


def days_to_units():
    print(f"20 days are {20 * calculation_to_units} {name_of_unit}")


days_to_units()   # Output: 20 days are 480 hours
days_to_units()   # Same output — called twice
```

---

## Comments in Python

Two ways to write comments:

```python
# Single-line comment — use # at the start of the line
x = 42  # You can also add a comment after code

"""
Multi-line comment (technically a string, but Python ignores it).
Use for longer notes or temporarily disabling code blocks.
"""
```

When to use comments:
- Explain **why** something is done (not what — the code shows that)
- Document complex logic
- Temporarily disable code you might want back later

---

## ✍️ Practice Exercises

1. Define a function `say_hello()` that prints "Hello, Python!"
2. Define a function `show_info()` that prints 3 different facts about Python
3. Call both functions 3 times each
4. Write a function `calculate_minutes_in_week()` that prints the number of minutes in a week

---

*Previous → [[04 - Built-in Functions]] | Next → [[02 - Parameters & Return Values]]*
