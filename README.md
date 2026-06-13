# Python Data Cleaning Basics

A beginner-friendly Python project covering core programming concepts, Pandas DataFrames, and practical data cleaning techniques using Python.

---

## Project Overview

This repository demonstrates the basics of Python programming and data cleaning using Pandas. It includes examples of variables, data types, lists, dictionaries, DataFrames, and common data cleaning operations.

The project is useful for beginners who want to learn how Python is used for data analysis and how raw datasets can be cleaned before further analysis or machine learning.

---

## Topics Covered

### Python Fundamentals

* Introduction to Python
* Variables
* Data types
* Printing values
* Checking data types

### Data Structures

* Lists
* Dictionaries
* Indexing and slicing
* Accessing values from lists and dictionaries

### Pandas DataFrames

* Creating DataFrames
* Accessing columns
* Selecting multiple columns
* Accessing rows by index
* Adding new columns
* Updating values
* Filtering rows
* Dropping columns

### Data Cleaning

* Loading datasets using Pandas
* Checking dataset information
* Viewing summary statistics
* Handling missing values
* Removing duplicate records
* Changing data types
* Fixing categorical inconsistencies

---

## Technologies Used

* Python
* Pandas
* Google Colab / Jupyter Notebook

---

## Datasets Used

This project uses sample datasets for practicing Python and data cleaning, including:

* California Housing Dataset
* Country-wise COVID-19 Dataset

---

## How to Run This Project

1. Clone this repository:

```bash
git clone https://github.com/MehwishAlam/python-data-cleaning-basics.git
```

2. Open the project folder:

```bash
cd python-data-cleaning-basics
```

3. Install the required library:

```bash
pip install pandas
```

4. Run the Python file:

```bash
python datacleaning.ipynb
```

---

## Key Data Cleaning Operations

### Check Missing Values

```python
df.isnull().sum()
```

### Remove Missing Values

```python
df = df.dropna()
```

### Remove Duplicate Records

```python
df.duplicated().sum()
df = df.drop_duplicates()
```

### Change Data Type

```python
df['total_rooms'] = df['total_rooms'].astype(int)
```

### Fix Categorical Inconsistency

```python
df['ocean_proximity'] = df['ocean_proximity'].replace("ISLAND", "INLAND")
```

---


## Repository Purpose

This repository is part of my Python and Data Science learning portfolio. It is designed to help beginners understand the basic workflow of data cleaning using Python and Pandas.
