# 📊 Project 03 — Inventory Spreadsheet Analyser

> Your first automation project. Use `openpyxl` to read a real Excel file, process its data with Python logic, and write results back to the file. This is one of the most practical Python skills for any business environment.

---

## 🎯 What You'll Build

A program that reads `inventory.xlsx` and performs 4 analyses:

1. **Products per supplier** — How many products does each company supply?
2. **Total inventory value per supplier** — What is the total stock value per company?
3. **Low stock alert** — Which products have fewer than 10 units?
4. **Write inventory value per product** — Calculate and write back to the spreadsheet

**The spreadsheet structure:**

| Product Number | Inventory | Price | Supplier |
|----------------|-----------|-------|----------|
| P001 | 45 | 12.99 | Company A |
| P002 | 8 | 89.50 | Company B |
| P003 | 120 | 4.99 | Company A |
| ... | ... | ... | ... |

---

## 📋 Concepts Used

- `pip install openpyxl`
- `openpyxl.load_workbook()`
- Sheet access: `workbook["Sheet1"]`
- Cell reading: `sheet.cell(row, column).value`
- `sheet.max_row` — total number of rows
- `range(2, max_row + 1)` — iterate from row 2 (skip header)
- Dictionaries for counting and summing
- Conditional logic for low stock check
- Writing back to cells and saving the file

---

## 🏗️ Setup

```bash
pip install openpyxl
```

Create `inventory.xlsx` manually or use any Excel file with the 4-column structure above.

---

## ✅ Full Solution

```python
# inventory_analyser.py
import openpyxl

# --- LOAD FILE ---
inventory_file = openpyxl.load_workbook("inventory.xlsx")
product_list = inventory_file["Sheet1"]

print(f"Loaded {product_list.max_row - 1} products\n")


# --- ANALYSIS 1: Products per supplier ---
print("=== Products Per Supplier ===")
products_per_supplier = {}

for row in range(2, product_list.max_row + 1):
    supplier_name = product_list.cell(row, 4).value

    if supplier_name in products_per_supplier:
        products_per_supplier[supplier_name] += 1
    else:
        products_per_supplier[supplier_name] = 1

for supplier, count in products_per_supplier.items():
    print(f"  {supplier}: {count} products")


# --- ANALYSIS 2: Total inventory value per supplier ---
print("\n=== Total Inventory Value Per Supplier ===")
total_value_per_supplier = {}

for row in range(2, product_list.max_row + 1):
    supplier_name = product_list.cell(row, 4).value
    inventory    = product_list.cell(row, 2).value
    price        = product_list.cell(row, 3).value
    item_value   = inventory * price

    if supplier_name in total_value_per_supplier:
        total_value_per_supplier[supplier_name] += item_value
    else:
        total_value_per_supplier[supplier_name] = item_value

for supplier, total in total_value_per_supplier.items():
    print(f"  {supplier}: €{total:,.2f}")


# --- ANALYSIS 3: Products with inventory < 10 ---
print("\n=== Low Stock Alert (< 10 units) ===")
low_stock_products = {}

for row in range(2, product_list.max_row + 1):
    product_number = product_list.cell(row, 1).value
    inventory      = product_list.cell(row, 2).value

    if inventory < 10:
        low_stock_products[product_number] = inventory

for product, stock in low_stock_products.items():
    print(f"  ⚠️  {product}: only {stock} units remaining")


# --- ANALYSIS 4: Write inventory value column back to spreadsheet ---
print("\n=== Writing Inventory Value Column to Spreadsheet ===")

# Add header to column 5
product_list.cell(1, 5).value = "Inventory Value"

for row in range(2, product_list.max_row + 1):
    inventory = product_list.cell(row, 2).value
    price     = product_list.cell(row, 3).value
    product_list.cell(row, 5).value = round(inventory * price, 2)

inventory_file.save("inventory_updated.xlsx")
print("  ✅ Saved as inventory_updated.xlsx")
```

---

## 🔥 Stretch Challenges

- [ ] Sort the supplier summary by product count (highest first)
- [ ] Add a "Reorder Needed" column (True/False) for stock < 10
- [ ] Calculate average price per supplier
- [ ] Read from multiple sheets in the same file
- [ ] Generate a text report file (`.txt`) summarising all 4 analyses

---

## ✅ Completion Checklist

- [ ] File loads without errors
- [ ] Analysis 1 shows correct product counts per supplier
- [ ] Analysis 2 shows correct total values per supplier
- [ ] Analysis 3 lists all products with stock < 10
- [ ] Analysis 4 writes the 5th column and saves the file
- [ ] `inventory_updated.xlsx` opens correctly in Excel
- [ ] At least one stretch challenge completed

---

*Previous → [[Project 02 - Goal Deadline Tracker]] | Next → [[Project 04 - GitLab API Client]]*
