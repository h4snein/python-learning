# 🔭 Variable Scope

> Scope determines where a variable is visible and accessible. Get this wrong and you'll wonder why your variables seem to "disappear."

---

## Two Types of Scope

### Global Variables
Defined **outside** any function. Accessible by all functions.

### Local Variables
Defined **inside** a function (including parameters). Only accessible within that function.

---

## Example

```python
# Global variables — accessible everywhere
name_of_unit = "hours"
calculation_to_units = 24


def days_to_units(num_of_days):
    # num_of_days = LOCAL (parameter)
    # name_of_unit, calculation_to_units = GLOBAL (accessible here)
    local_result = num_of_days * calculation_to_units  # local variable
    return f"{num_of_days} days are {local_result} {name_of_unit}"


def scope_check():
    print(name_of_unit)   # ✅ Global — accessible
    # print(num_of_days)  # ❌ Error — local to days_to_units, not here
    # print(local_result) # ❌ Error — local to days_to_units, not here
```

---

## What Happens When You Access an Undefined Variable

```python
def my_function():
    print(undefined_variable)  # NameError: name 'undefined_variable' is not defined

my_function()
```

PyCharm shows a **red underline** and says "Unresolved reference" before you even run it.

---

## Local Variables Can Share Names (No Conflict)

```python
x = 10  # Global x


def function_a():
    x = 99  # Local x — does NOT affect the global x
    print(x)  # 99


def function_b():
    print(x)  # Uses global x → 10


function_a()   # 99
function_b()   # 10
print(x)       # 10 — global unchanged
```

Each function has its own "namespace" — variables defined inside don't leak out.

---

## The Three Types of Variables in a Function

```python
global_var = "I'm global"


def my_function(param_var):
    # 1. Global variable (defined outside)
    print(global_var)     # ✅ accessible

    # 2. Parameter (passed in when calling)
    print(param_var)      # ✅ accessible — it's local

    # 3. Local variable (created inside)
    local_var = "I'm local"
    print(local_var)      # ✅ accessible


my_function("hello")
# print(local_var)  # ❌ NameError — doesn't exist outside
```

---

## Why Scope Matters

Scope prevents functions from accidentally messing with each other's data. Imagine two functions both using a variable named `count` — without scope, they'd overwrite each other's values.

With scope:
- Functions are **isolated** — they can't accidentally break each other
- You can use the same variable name in different functions safely
- Global variables are intentionally shared across the whole program

---

## Best Practice: Prefer Parameters Over Globals

```python
# ❌ Relies on global variable — fragile
name_of_unit = "hours"

def calculate():
    return 24 * calculation_to_units  # depends on global

# ✅ Self-contained — all input is explicit
def calculate(num_of_days, conversion_unit):
    return num_of_days * 24  # clear what goes in and comes out
```

> Functions that only use their parameters (no globals) are easier to test, reuse, and understand.

---

## ✍️ Practice Exercises

1. Create a global variable. Access it from two different functions.
2. Create two functions with a local variable named `result` — prove they don't interfere
3. Try accessing a local variable outside its function — what error do you get?
4. Rewrite a function that uses a global variable to use a parameter instead

---

*Previous → [[02 - Parameters & Return Values]] | Next → [[01 - Conditionals & Comparison Operators]]*
