# Customer Order Analysis with Python

A beginner-friendly Jupyter notebook that analyzes a small set of e-commerce orders using only Python's built-in data structures: lists, tuples, dictionaries and sets.

It groups customers by how much they spend, totals revenue by product category, and prints a summary report.

## About the project

This project was completed as part of the **Professional Certificate Program in Generative AI, Machine Learning, and Intelligent Automation** by Technology Innovation Hub of IIT Delhi, powered by Simplilearn.

## Dataset

The sample data is written directly in the notebook, so there is no file to download. It has 15 orders from 5 customers, across 3 categories: Home Essentials, Electronics and Clothing.

Each order is a tuple:

```python
# (customer, product, amount, category)
("Reshmi", "Fridge", 60, "Home Essentials")
```

## What the notebook does

1. **Stores the orders** in lists, tuples and a dictionary of products per customer.
2. **Classifies products** by category and lists the unique categories.
3. **Analyzes customers** by adding up their spending and placing them in a spending group.
4. **Generates insights**, such as revenue per category, the top three customers and who bought electronics.
5. **Compares categories** with set union, intersection and difference.
6. **Prints a final report** that brings the results together.

Customers are grouped by total spending:

| Group | Total spending |
|---|---|
| High Value Buyer | Above $100 |
| Moderate Buyer | $50 to $100 |
| Low Value Buyer | Below $50 |

## Results

**Spending by customer (Task 3)**

| Customer | Total | Group |
|---|---|---|
| Daphne | $160 | High Value Buyer |
| Jency | $95 | Moderate Buyer |
| Reshmi | $89 | Moderate Buyer |
| Tharshini | $53 | Moderate Buyer |
| Sowmiya | $12 | Low Value Buyer |

**Revenue by category (Task 4)**

| Category | Revenue |
|---|---|
| Clothing | $158 |
| Electronics | $135 |
| Home Essentials | $116 |
| **Total** | **$409** |

- Clothing brings in the most revenue.
- Daphne is the only customer who spent more than $100, and accounts for about 39% of all revenue.
- All five customers bought from all three categories.

## Python concepts used

- Lists, tuples, dictionaries and sets
- Dictionary methods: `get()`, `keys()`, `values()`, `items()`, `update()`
- Loops, conditionals and list comprehensions
- Sorting with `sorted()` and a `lambda` key
- Set operations: union, intersection and difference

## How to run it

You need Python 3 and Jupyter. The notebook uses no other libraries.

1. Download or clone this repository.
2. Install Jupyter if you don't have it:

   ```bash
   pip install notebook
   ```

3. Start it from the project folder, then open the `.ipynb` file:

   ```bash
   jupyter notebook
   ```

4. Run all the cells from top to bottom.

You can also open the notebook in VS Code with the Python and Jupyter extensions, or upload it to Google Colab.
