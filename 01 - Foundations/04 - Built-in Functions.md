# 🧰 Built-in Functions

> Python comes pre-loaded with dozens of functions you can use without writing them. These save you thousands of lines of work.

---

## What Are Built-in Functions?

Functions that Python developers already wrote and included in Python for you. You don't need to import anything — just call them.

---

## The Most Important Built-in Functions

### `print()`
Displays output to the console.
```python
print("Hello!")            # Hello!
print(42)                  # 42
print("Name:", "Alice")    # Name: Alice
print()                    # Blank line
```

### `input()`
Asks the user for input. Always returns a string.
```python
name = input("What's your name? ")
print(f"Hello, {name}!")
```

> **Remember:** `input()` always returns a string. To use the value as a number, cast it: `int(input(...))`

### `int()`, `float()`, `str()`
Type conversion (casting).
```python
int("42")         # 42
int(3.9)          # 3  ← truncates, doesn't round!
float("3.14")     # 3.14
str(100)          # "100"
```

### `type()`
Returns the data type of any value.
```python
type("hello")     # <class 'str'>
type(42)          # <class 'int'>
type([1, 2, 3])   # <class 'list'>
```

### `len()`
Returns the length of strings, lists, dicts, etc.
```python
len("Hello")        # 5
len([1, 2, 3, 4])   # 4
len({"a": 1})       # 1 (number of keys)
```

### `range()`
Creates a sequence of numbers — used in for loops.
```python
range(5)          # 0, 1, 2, 3, 4
range(2, 6)       # 2, 3, 4, 5
range(0, 10, 2)   # 0, 2, 4, 6, 8 (step of 2)
```

### `round()`
Rounds a float.
```python
round(3.14159, 2)   # 3.14
round(3.7)          # 4
```

### `abs()`
Absolute value (removes negative sign).
```python
abs(-10)    # 10
abs(10)     # 10
```

### `max()` and `min()`
Finds the largest or smallest value.
```python
max(3, 7, 2, 9)          # 9
min([10, 5, 8, 1])       # 1
max("apple", "banana")   # "banana" (alphabetical)
```

### `sum()`
Adds all values in a list.
```python
sum([10, 20, 30])    # 60
sum(range(1, 11))    # 55 (1+2+3...+10)
```

### `set()`
Converts a list to a set (removes duplicates).
```python
set([1, 2, 2, 3, 3])    # {1, 2, 3}
```

---

## Nested Function Calls

You can nest functions — execution goes **inside out**:

```python
print(type(int("42")))
#           ↑ 1st: int("42") → 42
#      ↑ 2nd: type(42) → <class 'int'>
# ↑ 3rd: print(<class 'int'>) → printed output
```

---

## String Methods (Called on the string itself)

These are functions specific to strings, called with dot notation:

```python
"hello".upper()          # "HELLO"
"  spaces  ".strip()     # "spaces"
"42".isdigit()           # True
"hello world".split()    # ["hello", "world"]
"a,b,c".split(",")       # ["a", "b", "c"]
"hello".replace("l","r") # "herro"
```

---

## List Methods

```python
my_list = [3, 1, 4, 1, 5]

my_list.append(9)    # Add to end → [3, 1, 4, 1, 5, 9]
my_list.remove(1)    # Remove first occurrence → [3, 4, 1, 5, 9]
my_list.sort()       # Sort in place → [1, 3, 4, 5, 9]
my_list.pop()        # Remove and return last item
len(my_list)         # Length
```

---

## ✍️ Practice Exercises

1. Use `input()` to ask for a number, convert it to int, multiply by 24, and print the result
2. Create a list `[5, 2, 8, 1, 9, 3]` and use `max()`, `min()`, `sum()`, `sorted()`
3. Use `len()` on a string, a list, and a dict — observe the results
4. Nest 3 function calls in one line: print the type of the int conversion of a string input

---

*Previous → [[03 - String Formatting & f-strings]] | Next → [[01 - Defining & Calling Functions]]*
