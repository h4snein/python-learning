# 📦 External Packages & pip

> Python's built-in modules are powerful, but the real magic is the ecosystem of thousands of external packages. pip is the tool that installs them.

---

## What Are External Packages?

Packages not included in Python's standard library — created by the community and published to **PyPI** (Python Package Index).

Examples:
- `openpyxl` — work with Excel files
- `django` — web framework
- `pandas` — data analysis
- `requests` — HTTP calls
- `boto3` — AWS SDK
- `numpy` — numerical computing

---

## PyPI — The Package Index

Browse all available packages at **[pypi.org](https://pypi.org)**

Search for what you need (e.g., "aws api", "excel spreadsheet", "web scraping") and you'll find multiple packages to choose from. Each page shows:
- Description
- Installation command
- Documentation links
- Latest version

---

## pip — Python's Package Manager

pip is included with Python 3. Use it from the terminal:

```bash
# Install a package
pip install openpyxl

# Install a specific version
pip install openpyxl==3.1.0

# Uninstall a package
pip uninstall django

# List installed packages
pip list

# Show details about a package
pip show openpyxl

# Upgrade a package
pip install --upgrade openpyxl
```

> On Mac, you may need `pip3` instead of `pip` to target Python 3.

---

## Installing in PyCharm (GUI Alternative)

In the latest PyCharm, there's a **Python Packages** tab at the bottom:
1. Search for any package name
2. See documentation and version info in-panel
3. Click **Install** — no terminal needed
4. Switch to "Installed" tab to see what you have

---

## Using an External Package

After installing, import it just like built-in modules:

```python
import openpyxl

# Load a workbook (Excel file)
inventory_file = openpyxl.load_workbook("inventory.xlsx")

# Get a specific sheet
product_list = inventory_file["Sheet1"]

# Read a cell value
cell_value = product_list.cell(row=2, column=4).value
print(cell_value)   # "Company A"
```

---

## Module vs Package vs Library

| Term | What it means | Example |
|------|--------------|---------|
| **Module** | A single `.py` file | `helper.py` |
| **Package** | A folder of modules with `__init__.py` | `openpyxl/` (the folder) |
| **Library** | Multiple packages together | openpyxl as a whole |

> In practice, people use these terms interchangeably. What matters is: install with pip, import in code.

---

## requirements.txt — Saving Your Dependencies

When sharing a project, list all required packages:

```bash
# Generate requirements file from current environment
pip freeze > requirements.txt

# Install all packages from requirements file
pip install -r requirements.txt
```

`requirements.txt` looks like:
```
openpyxl==3.1.2
requests==2.31.0
django==4.2.0
```

---

## Virtual Environments — Isolate Projects

Different projects may need different package versions. Virtual environments solve this:

```bash
# Create a virtual environment
python3 -m venv myenv

# Activate it (Mac/Linux)
source myenv/bin/activate

# Activate it (Windows)
myenv\Scripts\activate

# Now pip install only affects this project
pip install openpyxl

# Deactivate when done
deactivate
```

PyCharm handles virtual environments automatically when you create a new project.

---

## Popular Packages by Category

| Category | Package | What it does |
|----------|---------|-------------|
| HTTP requests | `requests` | Call APIs, download web pages |
| Data analysis | `pandas` | DataFrames, CSV, Excel analysis |
| Spreadsheets | `openpyxl` | Read/write Excel `.xlsx` files |
| Web framework | `django`, `flask` | Build web applications |
| AWS | `boto3` | Interact with all AWS services |
| Database | `sqlalchemy` | ORM for databases |
| Env variables | `python-dotenv` | Load `.env` files |
| CLI tools | `click`, `typer` | Build command-line apps |
| Testing | `pytest` | Write and run tests |
| Visualisation | `matplotlib` | Charts and graphs |

---

## ✍️ Practice Exercises

1. Install `requests` and make a GET request to `https://httpbin.org/get` — print the response
2. Install `openpyxl` and create a new Excel file with 3 rows of data
3. Create a `requirements.txt` for a project that uses `requests` and `openpyxl`
4. Search PyPI for a package that can send emails — install it and read the docs

---

*Previous → [[02 - Built-in Python Modules]] | Next → [[01 - Classes & Objects]]*
