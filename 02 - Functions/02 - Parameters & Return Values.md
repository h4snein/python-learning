# ⚙️ Parameters & Return Values

> Parameters let functions accept different inputs. Return values let functions give back results. Together, they make functions truly powerful.

---

## Parameters (Inputs)

Instead of hardcoding values inside the function, pass them in when calling it:

```python
def days_to_units(num_of_days, conversion_unit):
    if conversion_unit == "hours":
        result = num_of_days * 24
        print(f"{num_of_days} days are {result} hours")
    elif conversion_unit == "minutes":
        result = num_of_days * 24 * 60
        print(f"{num_of_days} days are {result} minutes")
    else:
        print("Unsupported conversion unit")


days_to_units(20, "hours")     # 20 days are 480 hours
days_to_units(35, "minutes")   # 35 days are 50400 minutes
days_to_units(10, "seconds")   # Unsupported conversion unit
```

---

## What Happens Under the Hood

When you call `days_to_units(20, "hours")`, Python internally creates:
```python
num_of_days = 20
conversion_unit = "hours"
```
...inside the function, then runs the function body.

The parameter names are local to the function — they're just placeholders.

---

## Return Values (Outputs)

If you want to use a function's result elsewhere, use `return`:

```python
def days_to_units(num_of_days, conversion_unit):
    if conversion_unit == "hours":
        return f"{num_of_days} days are {num_of_days * 24} hours"
    elif conversion_unit == "minutes":
        return f"{num_of_days} days are {num_of_days * 24 * 60} minutes"
    else:
        return "Unsupported unit"


# Save the returned value in a variable
result = days_to_units(20, "hours")
print(result)   # 20 days are 480 hours

# Use it directly
print(days_to_units(35, "minutes"))
```

> `return` exits the function immediately and sends the value back. Nothing after `return` in that function runs.

---

## print vs return — Key Difference

| | `print()` | `return` |
|--|-----------|---------|
| What it does | Displays to console | Sends value back to caller |
| Useful for | Debugging, display | Reusing the result elsewhere |
| Can you store it? | No (returns `None`) | Yes |

```python
def add(a, b):
    print(a + b)    # Prints but returns None

def add_v2(a, b):
    return a + b    # Returns the value — you can use it!

result = add(3, 5)     # result = None (can't use it)
result = add_v2(3, 5)  # result = 8 (useful!)
```

---

## Multiple Parameters

```python
def greet_user(first_name, membership_type):
    if membership_type == "premium":
        print(f"Welcome back, {first_name}! Enjoy your benefits.")
    else:
        print(f"Hello {first_name}! Consider upgrading.")


greet_user("Alice", "premium")
greet_user("Bob", "free")
```

---

## Default Parameter Values

```python
def greet(name, language="English"):
    if language == "French":
        print(f"Bonjour, {name}!")
    else:
        print(f"Hello, {name}!")


greet("Alice")            # Uses default → Hello, Alice!
greet("Alice", "French")  # Overrides default → Bonjour, Alice!
```

---

## Functions Without Return

If a function has no `return`, it returns `None`:

```python
def just_print():
    print("Hello")

result = just_print()   # Prints "Hello"
print(result)           # None — nothing was returned
```

PyCharm will warn: *"Function doesn't return anything"* if you try to assign such a function to a variable. This is your hint to add `return`.

---

## ✍️ Practice Exercises

1. Write `calculate_area(width, height)` that returns width × height
2. Write `is_adult(age)` that returns `True` if age ≥ 18, `False` otherwise
3. Write `days_to_seconds(num_of_days)` that returns the number of seconds
4. Write `format_greeting(name, city)` that returns `"Hello Alice from Paris!"`
5. Try assigning a function with no `return` to a variable — what do you get?

---

*Previous → [[01 - Defining & Calling Functions]] | Next → [[03 - Variable Scope]]*
