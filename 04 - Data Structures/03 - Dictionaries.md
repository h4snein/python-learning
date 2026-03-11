# 🗂️ Dictionaries

> Dictionaries store key-value pairs. Whenever you need labelled data — not just a list of values, but values with descriptions — use a dictionary.

---

## Creating Dictionaries

```python
# Empty dict
product = {}

# With initial values
product = {
    "name": "Laptop",
    "price": 999.99,
    "in_stock": True,
    "quantity": 50
}

# Another example
days_and_unit = {"days": 20, "unit": "hours"}
```

Syntax: **curly braces** `{ }` with `"key": value` pairs, comma-separated.

---

## Accessing Values

```python
product = {"name": "Laptop", "price": 999.99, "quantity": 50}

# Method 1: Square brackets (raises KeyError if key doesn't exist)
product["name"]      # "Laptop"
product["price"]     # 999.99

# Method 2: .get() (returns None if key doesn't exist — safer)
product.get("name")          # "Laptop"
product.get("discount")      # None (no error!)
product.get("discount", 0)   # 0 (custom default)
```

> Prefer `.get()` when you're not 100% sure the key exists.

---

## Modifying Dictionaries

```python
product = {"name": "Laptop", "price": 999.99}

# Update existing value
product["price"] = 799.99

# Add new key-value pair
product["category"] = "Electronics"

# Remove a key
del product["category"]
product.pop("name")    # Removes "name" and returns its value
```

---

## Checking if a Key Exists

```python
products_per_supplier = {"Company A": 25}

if "Company A" in products_per_supplier:
    print("Already exists!")
else:
    products_per_supplier["Company A"] = 1
```

---

## Looping Through Dictionaries

```python
inventory = {"Company A": 25, "Company B": 18, "Company C": 31}

# Keys only
for company in inventory:
    print(company)

# Values only
for count in inventory.values():
    print(count)

# Keys AND values (most common)
for company, count in inventory.items():
    print(f"{company}: {count} products")
```

---

## Real Example: Building a Dictionary Programmatically

Counting products per supplier from a spreadsheet:

```python
products_per_supplier = {}

for row in range(2, product_list.max_row + 1):
    supplier_name = product_list.cell(row, 4).value

    if supplier_name in products_per_supplier:
        # Supplier exists — increment count
        products_per_supplier[supplier_name] += 1
    else:
        # New supplier — start at 1
        products_per_supplier[supplier_name] = 1

print(products_per_supplier)
# {"Company A": 25, "Company B": 18, "Company C": 31}
```

---

## Nested Dictionaries

```python
users = {
    "alice": {"age": 28, "city": "Paris", "is_premium": True},
    "bob": {"age": 35, "city": "London", "is_premium": False}
}

users["alice"]["city"]      # "Paris"
users["bob"]["is_premium"]  # False
```

---

## Dictionary from Two Lists

```python
keys = ["name", "age", "city"]
values = ["Alice", 28, "Paris"]

profile = dict(zip(keys, values))
# {"name": "Alice", "age": 28, "city": "Paris"}
```

---

## All Dictionary Methods

```python
d = {"a": 1, "b": 2}

d.keys()     # dict_keys(["a", "b"])
d.values()   # dict_values([1, 2])
d.items()    # dict_items([("a", 1), ("b", 2)])
d.get("a")   # 1
d.get("c", "default")  # "default"
d.update({"c": 3})     # Add/update entries
d.pop("a")             # Remove key "a", return its value
len(d)                 # Number of key-value pairs
```

---

## ✍️ Practice Exercises

1. Create a dict of 3 countries and their capitals. Print each with a for loop
2. Add 2 new entries and update 1 existing entry
3. Build a word frequency counter: count how many times each word appears in a sentence
4. Create a nested dict representing 3 students, each with name, grade, and pass/fail status

---

*Previous → [[02 - Sets]] | Next → [[01 - Try Except]]*
