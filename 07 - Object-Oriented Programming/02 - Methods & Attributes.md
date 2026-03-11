# ⚙️ Methods & Attributes

> Methods are functions that belong to a class. Attributes are the data stored on each object. Together, they define what an object *is* and what it *can do*.

---

## Attributes — What an Object *Is*

Attributes store the state of an object. Set in `__init__`, accessed with dot notation.

```python
class GitLabProject:
    def __init__(self, name, owner, is_private=False):
        self.name = name
        self.owner = owner
        self.is_private = is_private
        self.collaborators = []   # Starts empty


project = GitLabProject("my-api", "alice")

# Read attributes
print(project.name)         # my-api
print(project.owner)        # alice
print(project.is_private)   # False

# Modify attributes directly
project.is_private = True
project.collaborators.append("bob")
```

---

## Methods — What an Object *Can Do*

Methods are functions inside a class. They always take `self` as first parameter.

```python
class GitLabProject:
    def __init__(self, name, owner):
        self.name = name
        self.owner = owner
        self.stars = 0

    def add_star(self):
        self.stars += 1

    def describe(self):
        return f"{self.name} by {self.owner} — ⭐ {self.stars}"

    def transfer_ownership(self, new_owner):
        old_owner = self.owner
        self.owner = new_owner
        print(f"Project transferred from {old_owner} to {new_owner}")


project = GitLabProject("cool-tool", "alice")
project.add_star()
project.add_star()
print(project.describe())           # cool-tool by alice — ⭐ 2
project.transfer_ownership("bob")   # Project transferred from alice to bob
```

---

## Special (Dunder) Methods

Python has many "magic" methods with double underscores:

```python
class Product:
    def __init__(self, name, price):
        self.name = name
        self.price = price

    def __str__(self):
        # Called by print() and str()
        return f"{self.name}: €{self.price:.2f}"

    def __repr__(self):
        # Called in the REPL and for debugging
        return f"Product(name='{self.name}', price={self.price})"

    def __eq__(self, other):
        # Called by == operator
        return self.name == other.name and self.price == other.price

    def __lt__(self, other):
        # Called by < operator (enables sorting)
        return self.price < other.price


laptop = Product("Laptop", 999.99)
phone  = Product("Phone", 499.99)

print(laptop)           # Laptop: €999.99
print(laptop == phone)  # False
print(phone < laptop)   # True

products = [laptop, phone]
products.sort()   # Works because __lt__ is defined
```

---

## Class Methods and Static Methods

```python
class User:
    user_count = 0   # Class attribute

    def __init__(self, name):
        self.name = name
        User.user_count += 1

    @classmethod
    def get_count(cls):
        # Works with the class itself, not an instance
        return f"Total users: {cls.user_count}"

    @staticmethod
    def validate_email(email):
        # Doesn't need self or cls — just a utility
        return "@" in email and "." in email


u1 = User("Alice")
u2 = User("Bob")

print(User.get_count())                     # Total users: 2
print(User.validate_email("alice@x.com"))   # True
```

---

## Inheritance — Building on Existing Classes

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "..."


class Dog(Animal):
    def speak(self):
        return f"{self.name} says: Woof!"


class Cat(Animal):
    def speak(self):
        return f"{self.name} says: Meow!"


dog = Dog("Rex")
cat = Cat("Whiskers")

print(dog.speak())   # Rex says: Woof!
print(cat.speak())   # Whiskers says: Meow!
```

The child class (`Dog`, `Cat`) inherits all methods from the parent (`Animal`) and can override them.

---

## Real Example: GitLab API Client (OOP Style)

```python
import requests


class GitLabClient:
    def __init__(self, base_url, private_token=None):
        self.base_url = base_url
        self.headers = {}
        if private_token:
            self.headers["PRIVATE-TOKEN"] = private_token

    def get_projects(self, username):
        url = f"{self.base_url}/users/{username}/projects"
        response = requests.get(url, headers=self.headers)
        return response.json()

    def list_project_names(self, username):
        projects = self.get_projects(username)
        for project in projects:
            print(project["name"])


client = GitLabClient("https://gitlab.com/api/v4")
client.list_project_names("some_username")
```

---

## ✍️ Practice Exercises

1. Add a `__str__` and `__eq__` method to a class you've already built
2. Build a `Student` class with a `grade()` method that returns "Pass" if score ≥ 50
3. Create a `Counter` class with `increment()`, `decrement()`, `reset()`, and `get_value()` methods
4. Use inheritance: create `Shape` parent class with `area()` method, then `Circle` and `Rectangle` children that override it

---

*Previous → [[01 - Classes & Objects]] | Next → [[Project 01 - Days to Hours Calculator]]*
