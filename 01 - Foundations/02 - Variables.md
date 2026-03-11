# 📦 Variables

> Variables give names to values so you can reference them in multiple places. Without variables, every change means hunting through thousands of lines of code.

---

## The Problem Variables Solve

```python
# Without variables — change the calculation in 4 places? Nightmare.
print("20 days are " + str(20 * 24 * 60) + " minutes")
print("35 days are " + str(35 * 24 * 60) + " minutes")
print("50 days are " + str(50 * 24 * 60) + " minutes")
print("110 days are " + str(110 * 24 * 60) + " minutes")
```

If you want seconds instead of minutes, you change the formula in 4 places. In a real app: hundreds of places.

**Solution:** Store the repeating part once, reference it everywhere.

```python
calculation_to_units = 24 * 60  # Change this one line = changes everywhere
name_of_unit = "minutes"
```

---

## Declaring Variables in Python

```python
variable_name = value
```

That's it. No type keyword. No `let`, `const`, `var`. Just name and value.

```python
days = 20
price = 19.99
username = "alice_42"
is_active = True
```

---

## Python Naming Convention: `snake_case`

Python uses **snake_case** — all lowercase, words separated by underscores:

```python
# ✅ Python standard (snake_case)
num_of_days = 20
user_input_number = 0
calculation_to_units = 24 * 60
name_of_unit = "hours"

# ❌ Other styles (work, but non-standard in Python)
numOfDays = 20        # camelCase — used in JS, not Python
NumOfDays = 20        # PascalCase — used for classes in Python
numofdays = 20        # unreadable
```

> **Rule:** If you're writing Python, use snake_case. Period.

---

## Reserved Words

Python has words with special meaning — you can't use them as variable names:

```python
# These are reserved — will cause a SyntaxError if used as variable names:
# if, else, elif, for, while, def, class, return, import, from,
# True, False, None, in, not, and, or, try, except, with, as...
```

You'll learn most of these naturally throughout the course.

---

## Using Variables

```python
# Define once
calculation_to_units = 24 * 60
name_of_unit = "minutes"

# Reference in multiple places
print(f"20 days are {20 * calculation_to_units} {name_of_unit}")
print(f"35 days are {35 * calculation_to_units} {name_of_unit}")
print(f"50 days are {50 * calculation_to_units} {name_of_unit}")

# Now if you want HOURS instead, change 2 lines:
calculation_to_units = 24
name_of_unit = "hours"
```

---

## Variables Can Hold Any Data Type

```python
name = "Alice"          # str
age = 28                # int
height = 1.72           # float
is_student = True       # bool
hobbies = ["coding", "reading"]  # list
profile = {"name": "Alice", "age": 28}  # dict
```

---

## Variables Can Be Reassigned

```python
score = 0
score = score + 10   # Now 10
score = score + 5    # Now 15

# Shorthand
score += 10   # Same as score = score + 10
score -= 5    # Same as score = score - 5
score *= 2    # Same as score = score * 2
```

---

## Good Naming = Self-Documenting Code

```python
# ❌ Vague — what is x? What is n?
x = 24
n = "hours"

# ✅ Descriptive — immediately clear
hours_per_day = 24
name_of_unit = "hours"
```

> Your variable names are your first documentation. Name them so the code reads like a sentence.

---

## ✍️ Practice Exercises

1. Create variables for: your name, age, city, and whether you're a student (boolean)
2. Create a variable `seconds_per_day` and calculate it correctly
3. Try using a reserved word as a variable name — what error do you get?
4. Reassign a variable 3 times and print it each time

---

*Previous → [[01 - Data Types]] | Next → [[03 - String Formatting & f-strings]]*
