# 🔁 For Loops

> A for loop iterates over a collection — a list, set, range, string, or dictionary. For every element, it runs the same block of code. Perfect for "do this for each item."

---

## Basic Syntax

```python
for element in collection:
    # code runs once per element
```

---

## Looping Over a List

```python
days = [10, 20, 35, 50]

for num_of_days in days:
    print(f"{num_of_days} days = {num_of_days * 24} hours")

# Output:
# 10 days = 240 hours
# 20 days = 480 hours
# 35 days = 840 hours
# 50 days = 1200 hours
```

The loop runs **exactly as many times as there are elements** in the list.

---

## Looping With `range()`

When you need to loop a specific number of times:

```python
for i in range(5):
    print(i)   # 0, 1, 2, 3, 4

for i in range(2, 6):
    print(i)   # 2, 3, 4, 5

for i in range(0, 10, 2):
    print(i)   # 0, 2, 4, 6, 8
```

> `range(start, stop, step)` — `stop` is **exclusive** (not included).

---

## Looping Over a String

```python
for char in "Python":
    print(char)
# P, y, t, h, o, n
```

---

## Looping Over a Dictionary

```python
products_per_supplier = {
    "Company A": 25,
    "Company B": 18,
    "Company C": 31
}

for supplier, count in products_per_supplier.items():
    print(f"{supplier}: {count} products")
```

---

## Using `enumerate()` — Index + Value

```python
months = ["January", "February", "March"]

for index, month in enumerate(months):
    print(f"{index + 1}. {month}")

# 1. January
# 2. February
# 3. March
```

---

## Real Example: Spreadsheet Row Processing

```python
# Reading rows from a spreadsheet (2 to max_row inclusive)
for row in range(2, product_list.max_row + 1):
    supplier_name = product_list.cell(row, 4).value
    inventory = product_list.cell(row, 2).value

    # Process each row...
    print(f"Supplier: {supplier_name}, Inventory: {inventory}")
```

Note: `range(2, max_row + 1)` starts at row 2 (skip header) and includes the last row (because `stop` is exclusive, we add 1).

---

## For Loop vs While Loop

| | `for` loop | `while` loop |
|--|------------|-------------|
| Best for | Known number of iterations | Unknown number — run until condition |
| Condition | Implicit (length of collection) | Explicit boolean condition |
| Risk | None — naturally ends | Can accidentally run forever |
| Example | Process every item in a list | Keep asking for input until "exit" |

---

## List Comprehension (Shorthand For Loop)

A compact way to build a list using a for loop:

```python
# Normal for loop
squares = []
for n in range(1, 6):
    squares.append(n * n)

# List comprehension — same result, one line
squares = [n * n for n in range(1, 6)]

# With condition
even_squares = [n * n for n in range(1, 11) if n % 2 == 0]
```

---

## ✍️ Practice Exercises

1. Loop over a list of names and print `"Hello, {name}!"`
2. Use `range()` to print the multiplication table for 7 (7×1 through 7×10)
3. Loop over a dictionary and print each key-value pair
4. Use a for loop to calculate the sum of a list without using `sum()`
5. Use list comprehension to create a list of all numbers divisible by 3 from 1 to 30

---

*Previous → [[02 - While Loops]] | Next → [[01 - Lists]]*
