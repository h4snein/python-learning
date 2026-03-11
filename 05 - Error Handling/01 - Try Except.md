# 🛡️ Try / Except

> try/except lets you handle errors gracefully instead of letting them crash your program. Every program that accepts user input needs this.

---

## The Problem

```python
user_input = input("Enter a number: ")
number = int(user_input)   # ❌ If user types "hello", this crashes!
# ValueError: invalid literal for int() with base 10: 'hello'
```

Unhandled errors show a scary traceback and kill your program. Users hate this.

---

## Basic try/except

```python
user_input = input("Enter a number: ")

try:
    number = int(user_input)
    print(f"{number} days = {number * 24} hours")
except ValueError:
    print("Your input is not a valid number — please try again!")
```

Python will:
1. **Try** to run the code in the `try` block
2. If a `ValueError` occurs, **jump** to the `except` block
3. Continue the program normally after the except block

---

## What is a ValueError?

When you try to convert something that can't be converted:

```python
int("hello")    # ValueError
int("3.14")     # ValueError — can't convert float string to int directly
int(-5)         # ✅ Works — negative numbers are valid ints
float("abc")    # ValueError
```

---

## Catching Multiple Error Types

```python
try:
    result = 10 / int(user_input)
except ValueError:
    print("Not a valid number!")
except ZeroDivisionError:
    print("Cannot divide by zero!")
```

---

## Catch All Errors (Use Sparingly)

```python
try:
    risky_code()
except Exception as e:
    print(f"Something went wrong: {e}")
```

> PyCharm warns that catching `Exception` is "too broad." Use specific error types when possible.

---

## try / except / else / finally

```python
try:
    number = int(user_input)
except ValueError:
    print("Invalid input!")
else:
    # Runs only if NO exception occurred
    print(f"Valid number: {number}")
finally:
    # ALWAYS runs, regardless of error or not
    print("Processing complete.")
```

---

## Real Example: Protected Input Loop

```python
user_input = ""

while user_input != "exit":
    user_input = input("Enter number of days (or 'exit'):\n")

    if user_input == "exit":
        break

    try:
        user_input_number = int(user_input)
        if user_input_number > 0:
            print(f"{user_input_number} days = {user_input_number * 24} hours")
        else:
            print("Please enter a positive number")
    except ValueError:
        print("Invalid input — please enter a whole number")
```

This program:
- Handles text input gracefully (ValueError caught)
- Handles negative numbers (if check)
- Allows "exit" to quit
- Never crashes

---

## try/except vs if/else Validation

| Approach | Best for |
|----------|----------|
| `if/else` | When you can check the condition before the action |
| `try/except` | When you can't predict what might fail, or multiple things could go wrong |

```python
# if approach — pre-validate
if user_input.isdigit():
    number = int(user_input)
else:
    print("Not a number")

# try approach — handle whatever breaks
try:
    number = int(user_input)
except ValueError:
    print("Not a number")
```

Both work. `try/except` is more Pythonic ("ask forgiveness, not permission").

---

## Common Python Exceptions

| Exception | When it occurs |
|-----------|----------------|
| `ValueError` | Wrong type of value (e.g., `int("abc")`) |
| `TypeError` | Wrong type of operation (e.g., `"5" + 5`) |
| `IndexError` | List index out of range |
| `KeyError` | Dict key doesn't exist |
| `ZeroDivisionError` | Division by zero |
| `FileNotFoundError` | File doesn't exist |
| `NameError` | Variable not defined |
| `AttributeError` | Object has no such attribute/method |

---

## ✍️ Practice Exercises

1. Write a program that asks for a number and handles invalid input with try/except
2. Deliberately cause an `IndexError` — then wrap it in try/except
3. Write a calculator that handles division and catches `ZeroDivisionError`
4. Use `finally` to always print "Thank you for using the program" regardless of input

---

*Previous → [[03 - Dictionaries]] | Next → [[01 - Creating Your Own Modules]]*
