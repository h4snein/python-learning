# ✍️ String Formatting & f-strings

> Combining text and variables is one of the most common things you'll do. Python gives you multiple ways — but f-strings are the one you should master.

---

## The Problem: Combining Text and Values

You have a number and want to display it in a sentence. In Python, you can't just add a string and a number directly:

```python
days = 20
print("Days: " + days)    # ❌ TypeError — can't add str and int
```

You must convert the number to a string first, OR use f-strings.

---

## Method 1: String Concatenation with `+` (Old Way)

```python
days = 20
hours = 20 * 24

print("20 days are " + str(hours) + " hours")
# Output: 20 days are 480 hours
```

Problems:
- Requires `str()` conversion — easy to forget
- Lots of `+` signs — messy and error-prone
- Spaces must be manually added inside the strings

---

## Method 2: f-strings (Modern, Preferred)

Put `f` before the opening quote. Wrap variables in `{ }`.

```python
days = 20
hours = 20 * 24

print(f"{days} days are {hours} hours")
# Output: 20 days are 480 hours
```

**Why f-strings are better:**
- No `str()` conversion needed — Python handles it
- Clean and readable
- Supports any expression inside `{ }`

> f-strings only work in **Python 3.6+**. If you're on Python 2, they won't work — another reason to always use Python 3.

---

## Expressions Inside f-strings

You can put full calculations and expressions inside `{ }`:

```python
days = 20
name_of_unit = "hours"

print(f"{days} days are {days * 24} {name_of_unit}")
# Output: 20 days are 480 hours

# Works with any expression
price = 99.99
discount = 0.1
print(f"You save €{price * discount:.2f} today!")
# Output: You save €10.00 today!
```

---

## Formatting Numbers Inside f-strings

```python
pi = 3.14159265

print(f"Pi is approximately {pi:.2f}")    # 2 decimal places → 3.14
print(f"Pi is approximately {pi:.4f}")    # 4 decimal places → 3.1416

price = 1234567.89
print(f"Price: {price:,.2f}")             # Comma separator → 1,234,567.89
```

---

## Multi-line Strings

```python
name = "Alice"
message = f"""
Dear {name},

Your account has been activated.
Welcome aboard!
"""
print(message)
```

---

## Newlines with `\n`

```python
print("Enter a number of days\n")
# The cursor moves to the next line after this message
```

`\n` is the **newline character** — works inside any string.

---

## Other Useful String Methods

```python
text = "Hello, World!"

text.upper()           # "HELLO, WORLD!"
text.lower()           # "hello, world!"
text.replace("Hello", "Hi")   # "Hi, World!"
text.split(", ")       # ["Hello", "World!"]
"  spaces  ".strip()   # "spaces" (removes leading/trailing whitespace)
"42".isdigit()         # True — is the string a digit?
"hello".isdigit()      # False
```

---

## `str()`, `int()`, `float()` — Type Conversion

```python
# User input is always a string
user_input = "20"

# Convert to int for calculations
number = int(user_input)      # "20" → 20
price = float("19.99")        # "19.99" → 19.99
text = str(100)               # 100 → "100"
```

---

## ✍️ Practice Exercises

1. Create variables for name, age, and city. Print a sentence using all three with an f-string
2. Calculate and print: how many seconds are in `n` days (use a variable for `n`)
3. Format a price to 2 decimal places using f-string formatting
4. Take a string like `"20,hours"` and use `.split(",")` to separate it into two values

---

*Previous → [[02 - Variables]] | Next → [[04 - Built-in Functions]]*
