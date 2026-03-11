# 📋 Lists

> Lists store ordered collections of items. Any time you see a sequence of data in an app — search results, cart items, rows in a spreadsheet — there's a list behind it.

---

## Creating Lists

```python
# Empty list
my_list = []

# List of strings
months = ["January", "February", "March"]

# List of numbers
prices = [19.99, 5.49, 99.00, 12.50]

# Mixed types — valid in Python
mixed = ["Alice", 30, True, 4.5]

# List of integers (duplicates allowed)
numbers = [10, 20, 10, 30, 10]
```

---

## Accessing Elements (Indexing)

Lists are **zero-indexed** — first element is at position 0:

```python
months = ["January", "February", "March", "April"]

months[0]    # "January"
months[1]    # "February"
months[2]    # "March"
months[-1]   # "April" (last element — negative indexing)
months[-2]   # "March" (second from last)
months[10]   # ❌ IndexError: list index out of range
```

---

## Modifying Lists

```python
fruits = ["apple", "banana"]

# Add to end
fruits.append("cherry")         # ["apple", "banana", "cherry"]

# Insert at position
fruits.insert(1, "mango")       # ["apple", "mango", "banana", "cherry"]

# Remove by value (first occurrence)
fruits.remove("banana")         # ["apple", "mango", "cherry"]

# Remove by index
del fruits[0]                   # ["mango", "cherry"]

# Remove and return last item
last = fruits.pop()             # last = "cherry", fruits = ["mango"]
```

---

## List Information

```python
numbers = [3, 1, 4, 1, 5, 9, 2, 6]

len(numbers)          # 8 — number of elements
numbers.count(1)      # 2 — how many times 1 appears
numbers.index(5)      # 4 — position of first 5
5 in numbers          # True — is 5 in the list?
```

---

## Sorting Lists

```python
numbers = [3, 1, 4, 1, 5, 9]

sorted_copy = sorted(numbers)   # Returns new sorted list — original unchanged
numbers.sort()                  # Sorts in place — modifies original
numbers.sort(reverse=True)      # Descending order
```

---

## Slicing — Get Part of a List

```python
months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun"]

months[1:4]    # ["Feb", "Mar", "Apr"] — index 1 to 3 (4 excluded)
months[:3]     # ["Jan", "Feb", "Mar"] — from start to index 2
months[3:]     # ["Apr", "May", "Jun"] — from index 3 to end
months[-2:]    # ["May", "Jun"] — last 2 elements
```

---

## Looping Through Lists

```python
suppliers = ["Company A", "Company B", "Company C"]

for supplier in suppliers:
    print(f"Processing: {supplier}")

# With index
for i, supplier in enumerate(suppliers):
    print(f"{i+1}. {supplier}")
```

---

## User Input as a List

When users provide comma-separated values:

```python
user_input = input("Enter values separated by commas: ")
# Example input: "10, 20, 30"

values_list = user_input.split(", ")  # ["10", "20", "30"]

for value in values_list:
    num = int(value)
    print(f"{num} days = {num * 24} hours")
```

---

## Common Mistake: IndexError

```python
items = ["a", "b", "c"]
print(items[3])   # ❌ IndexError — only indices 0, 1, 2 exist
```

Always check `len()` before accessing by index if you're unsure of the list size.

---

## ✍️ Practice Exercises

1. Create a list of 5 countries. Access the 1st and last using both positive and negative indexing
2. Add 2 items to a list, remove 1, and print the final list
3. Sort a list of numbers in descending order
4. Given `"10, 20, 30, 40"` as a string, split it and calculate the sum of all numbers

---

*Previous → [[03 - For Loops]] | Next → [[02 - Sets]]*
