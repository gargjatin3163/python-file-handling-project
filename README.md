# File Handling with Python 📂

## 📜 Project Description
This project demonstrates **file handling in Python** using different file types. It covers reading, writing, and modifying files in formats like `.txt`, `.csv`, and `.json`.

## 🚀 Features
- Read from and write to text files (`.txt`)
- Handle CSV data using Python's `csv` module
- Work with JSON files using the `json` module
- Modify file contents dynamically

## 💻 Code Examples
### Example 1
```python
#importing all required modules
import os
import csv
import json
````

### Example 2

```python
def load_data(main_folder):
    # Initialize empty dictionaries to store the data
    sales_data = {}
    product_details = {}
    product_descriptions = {}

    # ---------------------------
    # Load sales data from CSV file
    # ---------------------------
    sales_file_path = os.path.join(main_folder, 'sales_data.csv')
    with open(sales_file_path, newline='') as csvfile:
        reader = csv.DictReader(csvfile)
        for row in reader:
            # Get the SKU (unique product ID)
            sku = row['Product_SKU']
            # Collect sales for Day1 to Day14 as integers
            sales = [int(row[f'Day{i}']) for i in range(1, 15)]
            # Add to dictionary
            sales_data[sku] = sales

    # ---------------------------
    # Load product details from JSON files
    # ---------------------------
    details_folder = os.path.join(main_folder, 'product_details')
    for filename in os.listdir(details_folder):
        if filename.endswith('.json'):
            # Extract SKU from filename (e.g., details_ABC123.json → ABC123)
            sku = filename.split('_')[1].replace('.json', '')
            # Read and parse JSON content
            with open(os.path.join(details_folder, filename)) as f:
                product_details[sku] = json.load(f)

    # ---------------------------
    # Load product descriptions from TXT files
    # ---------------------------
    desc_folder = os.path.join(main_folder, 'product_descriptions')
    for filename in os.listdir(desc_folder):
        if filename.endswith('.txt'):
            # Extract SKU from filename (e.g., description_ABC123.txt → ABC123)
            sku = filename.split('_')[1].replace('.txt', '')
            # Read and strip extra whitespace
            with open(os.path.join(desc_folder, filename)) as f:
                product_descriptions[sku] = f.read().strip()

    # Return all three data dictionaries
    return sales_data, product_details, product_descriptions
```

### Example 3

```python
#Calling load_data function
sales_data, product_details, product_descriptions = load_data("mainfolder")
print("✅ Data loaded successfully!")
```

## 📂 How to Run

1. Clone this repository.
2. Open the `project.ipynb` file in Jupyter Notebook.
3. Run the cells in order to see file handling in action.

## 🛠 Requirements

* Python 3.x
* Jupyter Notebook
* Pandas (if CSV processing is included)