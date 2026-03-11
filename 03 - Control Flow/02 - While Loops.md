# 🔄 While Loops

> A while loop runs the same block of code repeatedly as long as a condition is True. Perfect for "keep running until something happens."

---

## Basic Syntax

```python
while condition:
    # code to repeat
```

The condition works exactly like an `if` condition — it evaluates to `True` or `False`. The loop keeps running as long as it's `True`.

---

## Simple Example: Count to 5

```python
count = 1

while count <= 5:
    print(count)
    count += 1   # IMPORTANT: update the variable, or loop forever!

# Output: 1, 2, 3, 4, 5
```

---

## Infinite Loop (Run Until Stopped)

For programs that should keep running until the user quits:

```python
while True:
    user_input = input("Enter a number (or 'exit'): ")
    print(f"You entered: {user_input}")
```

`True` is always True — the loop never stops on its own. You stop it manually (Ctrl+C in terminal, or Stop button in PyCharm).

---

## Loop with Exit Condition

Let users control when to stop:

```python
user_input = ""

while user_input != "exit":
    user_input = input("Enter a number (or 'exit' to quit): \n")
    # process user_input here
```

**Important:** Create `user_input = ""` BEFORE the loop. On the first run, Python checks `user_input != "exit"` — if the variable doesn't exist yet, you get a `NameError`.

---

## Full Example: Days-to-Hours Calculator (Interactive)

```python
user_input = ""

while user_input != "exit":
    user_input = input("Enter number of days (or 'exit' to quit):\n")

    if user_input == "exit":
        break   # Exit the loop immediately

    if user_input.isdigit():
        num_of_days = int(user_input)
        if num_of_days > 0:
            print(f"{num_of_days} days = {num_of_days * 24} hours")
        else:
            print("Please enter a positive number")
    else:
        print("Invalid input — please enter a number")
```

---

## `break` — Exit a Loop Early

```python
while True:
    user_input = input("Enter something: ")
    if user_input == "stop":
        break   # Immediately exits the loop
    print(f"You said: {user_input}")

print("Loop ended")
```

---

## `continue` — Skip to Next Iteration

```python
count = 0

while count < 10:
    count += 1
    if count % 2 == 0:
        continue   # Skip even numbers
    print(count)   # Only odd numbers print

# Output: 1, 3, 5, 7, 9
```

---

## Common Mistake: Infinite Loop

```python
count = 1

while count <= 5:
    print(count)
    # ❌ Forgot count += 1 — this runs forever!
```

Always make sure your loop's condition will eventually become `False`.

---

## While Loop vs If Statement

They look similar — the key difference is repetition:

```python
# if — runs once
if age > 18:
    print("Adult")

# while — runs repeatedly until condition is False
while attempts < 3:
    password = input("Enter password: ")
    attempts += 1
```

---

## ✍️ Practice Exercises

1. Write a loop that counts from 1 to 10
2. Write a loop that accepts user input until the user types "quit"
3. Write a number guessing game: pick a number, let user guess until correct
4. Write a loop that accepts numbers and keeps a running total — stops when user types "done"

---

*Previous → [[01 - Conditionals & Comparison Operators]] | Next → [[03 - For Loops]]*
