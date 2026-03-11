# 📅 Project 02 — Goal Deadline Tracker

> A useful, real-world tool that calculates how much time is left until any deadline. You'll use the `datetime` built-in module and practice working with dates.

---

## 🎯 What You'll Build

A program where the user enters a goal and a deadline date. The program tells them exactly how many **days** and **hours** are remaining.

**Example session:**
```
Enter your goal and deadline in format 'goal:DD.MM.YYYY':
Learn Python:12.08.2026

Dear user, time remaining for your goal 'Learn Python' is:
  → 153 days
  → 3672 hours

Good luck! You've got this.
```

---

## 📋 Concepts Used

- `from datetime import datetime`
- `datetime.strptime()` — convert string to date
- `datetime.today()` — get current date/time
- Date arithmetic (subtraction gives a `timedelta`)
- `.days` and `.total_seconds()` on `timedelta`
- String `.split()` and list indexing
- f-strings
- try/except for invalid date format

---

## 🏗️ Starter Template

```python
# goal_tracker.py
from datetime import datetime

date_format = "%d.%m.%Y"
user_input_message = "Enter your goal and deadline (format: 'goal:DD.MM.YYYY'):\n"


def calculate_days_remaining(deadline_str):
    # TODO: convert deadline_str to a datetime using strptime
    # TODO: get today's date with datetime.today()
    # TODO: calculate the difference
    # TODO: return days remaining
    pass


def process_input(user_input):
    # TODO: split user_input on ":"
    # TODO: extract goal and deadline_str
    # TODO: call calculate_days_remaining
    # TODO: print the result message
    pass


user_input = input(user_input_message)
process_input(user_input)
```

---

## ✅ Full Solution

```python
# goal_tracker.py
from datetime import datetime

date_format = "%d.%m.%Y"
user_input_message = "Enter your goal and deadline (e.g. Learn Python:12.08.2026):\n"


def calculate_time_remaining(deadline_str):
    try:
        deadline_date = datetime.strptime(deadline_str.strip(), date_format)
        today = datetime.today()
        time_diff = deadline_date - today

        if time_diff.days < 0:
            return None, "That deadline has already passed!"

        days_remaining = time_diff.days
        hours_remaining = int(time_diff.total_seconds() / 3600)
        return days_remaining, hours_remaining

    except ValueError:
        return None, f"Invalid date format. Please use DD.MM.YYYY (e.g. 12.08.2026)"


def process_input(user_input):
    if ":" not in user_input:
        print("Invalid format — please use 'goal:DD.MM.YYYY'")
        return

    parts = user_input.split(":")
    goal = parts[0].strip()
    deadline_str = parts[1].strip()

    days, hours = calculate_time_remaining(deadline_str)

    if days is None:
        print(f"Error: {hours}")   # hours contains the error message here
        return

    print(f"\nDear user, time remaining for your goal '{goal}' is:")
    print(f"  → {days} days")
    print(f"  → {hours} hours")
    print("\nGood luck! You've got this. 💪")


# --- MAIN ---
user_input = input(user_input_message)
process_input(user_input)
```

---

## 🔥 Stretch Challenges

- [ ] Run in a loop so the user can track multiple goals
- [ ] Add a message based on urgency:
  - `< 7 days` → "⚠️ This is very soon!"
  - `< 30 days` → "📅 Less than a month to go"
  - `> 90 days` → "🌱 You have plenty of time — start building habits!"
- [ ] Accept multiple goals at once (comma-separated) and show all
- [ ] Calculate what percentage of the time to the deadline has passed (needs a start date too)

---

## ✅ Completion Checklist

- [ ] Valid input shows days and hours remaining
- [ ] Invalid date format shows a helpful error message
- [ ] Past deadline shows a message instead of a negative number
- [ ] Wrong format (no colon) handled gracefully
- [ ] At least one stretch challenge completed

---

*Previous → [[Project 01 - Days to Hours Calculator]] | Next → [[Project 03 - Inventory Spreadsheet Analyser]]*
