# 🔒 Sets

> Sets store unique values. If you need to eliminate duplicates, or don't care about order, use a set.

---

## Creating Sets

```python
# From scratch
months = {"January", "February", "March"}

# From a list (removes duplicates!)
numbers_with_dupes = [10, 20, 10, 30, 10]
unique_numbers = set(numbers_with_dupes)   # {10, 20, 30}
```

Syntax: **curly braces** `{ }` — but no key-value pairs (that would be a dict).

---

## Sets vs Lists — Key Differences

| | List | Set |
|--|------|-----|
| Duplicates | ✅ Allowed | ❌ Not allowed |
| Order | ✅ Preserved | ❌ Random |
| Index access `[0]` | ✅ Yes | ❌ No |
| `in` check | Slower (searches linearly) | Faster (hashed) |

---

## Adding and Removing Elements

```python
my_set = {"January", "February", "March"}

my_set.add("April")       # Add one element
my_set.remove("January")  # Remove element (error if not found)
my_set.discard("May")     # Remove if exists (no error if missing)
```

---

## Looping Through a Set

You can't access by index — only by looping:

```python
for month in my_set:
    print(month)   # Order is random each run!
```

---

## Set Operations (Mathematical)

```python
set_a = {1, 2, 3, 4}
set_b = {3, 4, 5, 6}

set_a | set_b    # Union — all elements: {1, 2, 3, 4, 5, 6}
set_a & set_b    # Intersection — common elements: {3, 4}
set_a - set_b    # Difference — in A but not B: {1, 2}
set_a ^ set_b    # Symmetric difference — in A or B, not both: {1, 2, 5, 6}
```

---

## Real-World Use Case: Removing Duplicates

```python
user_input = input("Enter days (comma-separated): ")
# User enters: "10, 20, 10, 30, 10"

values_list = user_input.split(", ")
values_set = set(values_list)    # {"10", "20", "30"} — duplicates removed

for value in values_set:
    num = int(value)
    print(f"{num} days = {num * 24} hours")
# Calculates each unique value once — no duplicates
```

---

## Checking Membership

```python
approved_users = {"alice", "bob", "charlie"}

if "alice" in approved_users:
    print("Access granted")

if "eve" not in approved_users:
    print("Unknown user")
```

Sets are much faster than lists for `in` checks when you have large collections.

---

## ✍️ Practice Exercises

1. Create a list with duplicate values, convert to a set, and print the result
2. Add 3 items to a set and remove 1. Print the final set
3. Create two sets and find their intersection and union
4. Use a set to find all unique words in this sentence: `"the cat sat on the mat the cat"`

---

*Previous → [[01 - Lists]] | Next → [[03 - Dictionaries]]*
