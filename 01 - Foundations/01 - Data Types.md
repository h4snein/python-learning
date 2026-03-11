# 🔢 Data Types

> Data types are the atoms of Python. Every value you work with has a type. Python has 7 core data types you'll use constantly.

---

## 1. String (`str`)

Text — any character from your keyboard wrapped in quotes.

```python
"Hello, World!"
'Single quotes work too'
"user@email.com"
"42"          # This is a STRING, not a number
""            # Empty string — valid
```

> Python accepts both `"double"` and `'single'` quotes. No difference. Pick one and be consistent.

---

## 2. Integer (`int`)

Whole numbers — positive, negative, or zero.

```python
42
-7
0
1_000_000    # Underscores allowed for readability (= 1000000)
```

---

## 3. Float (`float`)

Decimal numbers — for prices, weights, measurements.

```python
3.14
19.99
-0.5
1.0          # Still a float, not an int
```

---

## 4. Boolean (`bool`)

Only two possible values: `True` or `False`.

```python
True
False
```

> **Crucial:** Capital T and F. `true` and `false` are NOT valid Python — they're just variable names.

Used for logic conditions:
```python
is_valid = True
is_logged_in = False
```

---

## 5. List (`list`)

An ordered, mutable collection. Allows duplicates.

```python
[1, 2, 3]
["January", "February", "March"]
[10, 20, 10, 30]   # Duplicates allowed
["Alice", 30, True]  # Mixed types — valid in Python
[]                   # Empty list
```

Syntax: **square brackets** `[ ]`

---

## 6. Set (`set`)

An unordered collection. **No duplicates**.

```python
{1, 2, 3}
{"January", "February", "March"}
```

Syntax: **curly braces** `{ }` (but no key-value pairs)

---

## 7. Dictionary (`dict`)

Key-value pairs. Like a lookup table.

```python
{"name": "Alice", "age": 28, "is_premium": True}
{"days": 20, "unit": "hours"}
```

Syntax: **curly braces** `{ }` with `key: value` pairs

---

## Checking Types with `type()`

Python gives you a built-in function to check any value's type:

```python
type("hello")    # <class 'str'>
type(42)         # <class 'int'>
type(3.14)       # <class 'float'>
type(True)       # <class 'bool'>
type([1, 2])     # <class 'list'>
type({1, 2})     # <class 'set'>
type({"a": 1})   # <class 'dict'>
```

---

## Type Conversion (Casting)

Converting between types:

```python
int("42")       # "42" (string) → 42 (int)
str(100)        # 100 (int) → "100" (string)
float("3.14")   # "3.14" (string) → 3.14 (float)
set([1, 2, 2])  # [1, 2, 2] (list) → {1, 2} (set — removes dups)
```

> Input from users is **always a string**. If you need a number, you must cast it: `int(user_input)`

---

## Quick Reference

| Type | Example | Syntax marker |
|------|---------|--------------|
| `str` | `"hello"` | Quotes |
| `int` | `42` | Plain number |
| `float` | `3.14` | Number with dot |
| `bool` | `True` / `False` | Capital T/F |
| `list` | `[1, 2, 3]` | `[ ]` |
| `set` | `{1, 2, 3}` | `{ }` no keys |
| `dict` | `{"k": "v"}` | `{ }` with `:` |

---

## ✍️ Practice Exercises

1. Use `type()` to check the type of: `"42"`, `42`, `42.0`, `True`, `[42]`, `{42}`
2. Convert the string `"100"` to an integer and multiply it by 3
3. Create a list of 5 cities. Create a set from that list. What happens with duplicates?
4. Create a dict representing a product with: name, price, stock count, in_stock (bool)

---

*Previous → [[Python Overview & Use Cases]] | Next → [[02 - Variables]]*
