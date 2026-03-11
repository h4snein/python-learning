# ⚖️ Conditionals & Comparison Operators

> Conditionals give your program the ability to make decisions. This is the core of all application logic.

---

## Comparison Operators

These always return `True` or `False`:

| Operator | Meaning | Example |
|----------|---------|---------|
| `>` | Greater than | `10 > 5` → `True` |
| `<` | Less than | `3 < 7` → `True` |
| `>=` | Greater or equal | `5 >= 5` → `True` |
| `<=` | Less or equal | `4 <= 5` → `True` |
| `==` | Equal to | `10 == 10` → `True` |
| `!=` | Not equal to | `10 != 5` → `True` |

> **Crucial:** `=` assigns a value. `==` compares values. Never confuse them.

---

## if / elif / else

```python
def validate_input(num_of_days):
    if num_of_days > 0:
        return f"{num_of_days} days = {num_of_days * 24} hours"
    elif num_of_days == 0:
        return "You entered zero — please enter a positive number."
    else:
        return "You entered a negative number — no conversion for you!"


print(validate_input(10))    # Calculation
print(validate_input(0))     # Zero message
print(validate_input(-5))    # Negative message
```

**Rules:**
- `if` — checked first (has a condition)
- `elif` — checked if `if` was False (has a condition)
- `else` — runs if all above were False (no condition needed)
- You can have as many `elif` blocks as you want

---

## Indentation is Everything

Python uses **indentation** (spaces) instead of curly braces to define code blocks:

```python
if condition:
    # This runs if condition is True
    # This too
    # And this
# This is OUTSIDE the if block
```

> Always use **4 spaces** for indentation (PyCharm does this automatically). Never mix tabs and spaces.

---

## Boolean Values

Comparisons return booleans — you can print or store them:

```python
age = 25

result = age > 18
print(result)      # True
print(type(result))  # <class 'bool'>

is_valid = "42".isdigit()
print(is_valid)    # True
```

---

## Logical Operators

Combine multiple conditions:

### `and` — both must be True
```python
age = 25
has_id = True

if age >= 18 and has_id:
    print("Entry allowed")
```

### `or` — at least one must be True
```python
is_premium = False
cart_total = 55

if cart_total > 50 or is_premium:
    print("Free shipping!")
```

### `not` — flips True to False
```python
is_logged_in = False

if not is_logged_in:
    print("Please log in to continue")
```

---

## `in` Operator — Check Membership

```python
user_input = "exit"

if user_input in ["exit", "quit", "q"]:
    print("Goodbye!")

# Works for strings too
if "py" in "python":
    print("python contains 'py'")
```

---

## Nested if/elif/else

```python
def validate_and_calculate(user_input):
    if user_input.isdigit():              # First: is it a number?
        num = int(user_input)
        if num > 0:                       # Second: is it positive?
            return f"{num} days = {num * 24} hours"
        elif num == 0:
            return "Please enter a positive number"
        else:
            return "Negative numbers not accepted"
    else:
        return "Input is not a valid number"
```

> Avoid nesting more than 2–3 levels deep. It gets very hard to read.

---

## Real-World Examples

```python
# Login validation
password = input("Enter password: ")
if password == "secure123":
    print("Access granted")
else:
    print("Wrong password")

# Premium content gate
membership = "free"
if membership != "premium":
    print("Upgrade to access this content")
else:
    print("Welcome, premium member!")

# Age check with AND
age = int(input("Age: "))
has_ticket = True
if age >= 18 and has_ticket:
    print("You may enter")
```

---

## ✍️ Practice Exercises

1. Write a function that classifies a number as positive, negative, or zero
2. Write a grade calculator: 90+ = A, 80+ = B, 70+ = C, below 70 = F
3. Check if a user's input is a digit AND a positive number — return appropriate messages
4. Use `or` to allow free shipping if cart > €50 OR user has a coupon code

---

*Previous → [[03 - Variable Scope]] | Next → [[02 - While Loops]]*
