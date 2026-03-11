# 🏗️ Classes & Objects

> Object-Oriented Programming (OOP) is how you model real-world things in code. Everything in Python is an object — classes are the blueprints that create them.

---

## The Core Idea

A **class** is a blueprint. An **object** (instance) is the thing built from that blueprint.

```
Class: User
  └── Object: alice (name="Alice", age=28)
  └── Object: bob   (name="Bob",   age=35)
  └── Object: carol (name="Carol", age=22)
```

All three users share the same structure (class) but have different values (instance data).

---

## Defining a Class

```python
class User:
    pass   # Empty class — valid Python
```

Naming convention: **PascalCase** for class names (unlike snake_case for everything else).

---

## The `__init__` Method (Constructor)

Runs automatically when you create an object. This is where you set the initial data.

```python
class User:
    def __init__(self, name, age, email):
        self.name = name
        self.age = age
        self.email = email
```

- `self` = the object being created (always first parameter)
- `self.name = name` = stores `name` as an attribute on this object

---

## Creating Objects (Instantiation)

```python
alice = User("Alice", 28, "alice@email.com")
bob   = User("Bob",   35, "bob@email.com")

# Access attributes
print(alice.name)    # Alice
print(bob.age)       # 35
print(alice.email)   # alice@email.com
```

---

## Methods — Functions Inside a Class

```python
class User:
    def __init__(self, name, age, email, is_premium=False):
        self.name = name
        self.age = age
        self.email = email
        self.is_premium = is_premium

    def greet(self):
        print(f"Hello, I'm {self.name}!")

    def upgrade_to_premium(self):
        self.is_premium = True
        print(f"{self.name} is now a premium member!")

    def get_info(self):
        return f"{self.name} | Age: {self.age} | Premium: {self.is_premium}"


alice = User("Alice", 28, "alice@email.com")
alice.greet()                  # Hello, I'm Alice!
alice.upgrade_to_premium()     # Alice is now a premium member!
print(alice.get_info())        # Alice | Age: 28 | Premium: True
```

---

## Class Attributes vs Instance Attributes

```python
class Product:
    # Class attribute — shared by ALL instances
    tax_rate = 0.2

    def __init__(self, name, price):
        # Instance attributes — unique to each object
        self.name = name
        self.price = price

    def price_with_tax(self):
        return self.price * (1 + Product.tax_rate)


laptop = Product("Laptop", 999.99)
phone  = Product("Phone", 499.99)

print(laptop.price_with_tax())   # 1199.99
print(phone.price_with_tax())    # 599.99
print(Product.tax_rate)          # 0.2 — accessed on the class itself
```

---

## The `__str__` Method — String Representation

```python
class User:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __str__(self):
        return f"User({self.name}, age {self.age})"


alice = User("Alice", 28)
print(alice)    # User(Alice, age 28) ← uses __str__
str(alice)      # "User(Alice, age 28)"
```

Without `__str__`, `print(alice)` shows something like `<__main__.User object at 0x10f3b2d90>`.

---

## Why Classes?

| Without OOP | With OOP |
|------------|---------|
| Lots of separate variables per "thing" | Bundle data + behaviour together |
| Functions scattered everywhere | Methods live with the data they act on |
| Hard to create multiple similar items | One class = unlimited objects |
| Logic gets tangled | Clean separation of concerns |

---

## Real-World Example: Inventory Item

```python
class InventoryItem:
    def __init__(self, product_number, inventory_count, price, supplier):
        self.product_number = product_number
        self.inventory_count = inventory_count
        self.price = price
        self.supplier = supplier

    def total_value(self):
        return self.inventory_count * self.price

    def needs_reorder(self, threshold=10):
        return self.inventory_count < threshold

    def __str__(self):
        return f"Product {self.product_number} | Stock: {self.inventory_count} | €{self.price}"


item = InventoryItem("P001", 5, 49.99, "Company A")
print(item)                   # Product P001 | Stock: 5 | €49.99
print(item.total_value())     # 249.95
print(item.needs_reorder())   # True
```

---

## ✍️ Practice Exercises

1. Create a `Car` class with attributes: make, model, year, mileage — and a method `drive(km)` that adds to mileage
2. Create a `BankAccount` class with `deposit()`, `withdraw()`, and `get_balance()` methods
3. Add a `__str__` method to your classes and test `print(object)`
4. Create 3 different instances from the same class with different data

---

*Previous → [[03 - External Packages & pip]] | Next → [[02 - Methods & Attributes]]*
