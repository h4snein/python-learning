# 🧮 Project 01 — Days to Hours Calculator

> Your first real Python program. Combines variables, functions, user input, conditionals, loops, and error handling into one working application.

---

## 🎯 What You'll Build

A command-line calculator that:
- Accepts user input of days AND desired unit (hours or minutes)
- Validates the input (must be a positive integer)
- Handles bad input gracefully (no crashes)
- Accepts multiple calculations without restarting
- Exits cleanly when the user types "exit"

**Example session:**
```
Enter number of days and conversion unit (e.g. 20:hours):
20:hours
20 days are 480 hours

Enter number of days and conversion unit (e.g. 20:hours):
abc:hours
Your input is not a valid number — please try again!

Enter number of days and conversion unit (e.g. 20:hours):
exit
```

---

## 📋 Concepts Used

- Variables and data types
- f-strings
- Functions with parameters and return values
- Variable scope
- if / elif / else
- while loop
- try / except
- String methods: `.split()`, `.isdigit()`
- Dictionaries

---

## 🏗️ Starter Template

Create a file called `days_calculator.py` and build from this outline:

```python
# days_calculator.py

# --- CONSTANTS ---
HOURS_PER_DAY = 24
MINUTES_PER_DAY = 24 * 60

user_input_message = "Enter number of days and conversion unit (e.g. 20:hours):\n"


# --- CONVERSION FUNCTION ---
def days_to_units(num_of_days, conversion_unit):
    # TODO: return the correct string for hours or minutes
    # TODO: handle unsupported units
    pass


# --- VALIDATION + EXECUTION FUNCTION ---
def validate_and_execute(days_and_unit_dict):
    # TODO: try to convert "days" value to int
    # TODO: validate it's positive
    # TODO: call days_to_units and print the result
    pass


# --- MAIN LOOP ---
user_input = ""

while user_input != "exit":
    user_input = input(user_input_message)

    if user_input == "exit":
        break

    # TODO: split user_input on ":" to get days and unit
    # TODO: build a dict {"days": ..., "unit": ...}
    # TODO: call validate_and_execute
```

---

## ✅ Full Solution

```python
# days_calculator.py

user_input_message = "Enter number of days and unit (e.g. 20:hours or 20:minutes):\n"


def days_to_units(num_of_days, conversion_unit):
    if conversion_unit == "hours":
        return f"{num_of_days} days are {num_of_days * 24} hours"
    elif conversion_unit == "minutes":
        return f"{num_of_days} days are {num_of_days * 24 * 60} minutes"
    else:
        return f"Unsupported unit: '{conversion_unit}'. Try 'hours' or 'minutes'."


def validate_and_execute(days_and_unit_dict):
    try:
        num_of_days = int(days_and_unit_dict["days"])
        conversion_unit = days_and_unit_dict["unit"].strip()

        if num_of_days > 0:
            result = days_to_units(num_of_days, conversion_unit)
            print(result)
        elif num_of_days == 0:
            print("You entered zero — please enter a positive number.")
        else:
            print("Negative numbers are not valid — please enter a positive number.")

    except ValueError:
        print("Your input is not a valid number — please try again!")


# --- MAIN LOOP ---
user_input = ""

while user_input != "exit":
    user_input = input(user_input_message)

    if user_input == "exit":
        print("Goodbye!")
        break

    if ":" not in user_input:
        print("Invalid format — please use 'days:unit' (e.g. 20:hours)")
        continue

    parts = user_input.split(":")
    days_and_unit_dict = {
        "days": parts[0],
        "unit": parts[1]
    }

    validate_and_execute(days_and_unit_dict)
```

---

## 🔥 Stretch Challenges

- [ ] Add support for `seconds` as a conversion unit
- [ ] Add support for `weeks` as input (e.g. `3:weeks:hours` → 3 weeks to hours)
- [ ] Accept a comma-separated list of days (e.g. `10,20,30:hours`) and calculate all
- [ ] Print a summary at exit: "You made X calculations this session"

---

## ✅ Completion Checklist

- [ ] Program runs without errors
- [ ] Valid positive input gives correct calculation
- [ ] Zero input gives the zero message
- [ ] Negative input gives the negative message
- [ ] Text input doesn't crash the program
- [ ] "exit" exits cleanly
- [ ] Wrong unit gives a helpful message
- [ ] At least one stretch challenge completed

---

*Previous → [[02 - Methods & Attributes]] | Next → [[Project 02 - Goal Deadline Tracker]]*
