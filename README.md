🐼 Learning Pandas
A beginner-friendly Jupyter notebook for learning the Pandas library in Python, written in Uzbek.

📖 About
This notebook covers the fundamentals of the Pandas library — one of the most popular data manipulation tools in Python. It is designed for beginners and walks through core concepts step by step with real examples and practice tasks.

📚 What's Inside
1️⃣ Section 1 — DataFrame Basics

What is a DataFrame?
What is a Column?
Reading CSV files with read_csv
Writing CSV files with to_csv
Previewing data with head() and tail()
Getting info with info()
Adding new columns to a DataFrame
shape, columns, index, describe()
🧪 Practice: Salon cars dataset


2️⃣ Section 2 — Filtering, Sorting & Datetime

Filtering rows with conditions (<, >, ==)
Multiple conditions with & (and) and | (or)
String-based filtering
value_counts() — how many times each value repeats
count() — total number of elements
Sorting with sort_values() (single & multiple columns)
Converting strings to datetime with pd.to_datetime()
Extracting year, month, day, hour, minute, second
Creating time-of-day categories with pd.cut()
🧪 Practice: User login datetime dataset


3️⃣ Section 3 — Data Cleaning & Preprocessing

Missing values (NaN) — what they are and why they matter
isna() — finding where missing values are
isna().sum() — counting missing values per column
fillna() — filling missing values:

with mean
with forward fill (ffill)
with backward fill (bfill)


drop_duplicates() — removing duplicate rows
Removing duplicates by specific columns with keep="first" / keep="last"
apply() — applying a function to every row or value
lambda — writing short inline functions
drop(columns=[...]) — removing columns
Saving to JSON with to_json()
🧪 Practice: User salary dataset with NaN values


4️⃣ Section 4 — GroupBy & Aggregations

groupby() — grouping rows by a column
mean(), sum(), max(), min(), count(), median() on groups
agg([...]) — applying multiple aggregations at once
🧪 Practice: Finding the user with the highest total salary


5️⃣ Section 5 — Concat, Merge & Pivot Table

pd.concat() — combining DataFrames vertically (stacking rows)
pd.merge() — joining DataFrames on a common column
Join types:

inner — only matching rows (intersection)
left — keep all left rows
right — keep all right rows
outer — keep all rows from both


Pivot Table with pd.pivot_table():

index, columns, values, aggfunc


🧪 Real Project: Full pipeline — preprocessing → enrichment → filtering → groupby → merge → pivot → save


6️⃣ Section 6 — Performance & Memory Optimization

Checking memory usage with info(memory_usage="deep")
Reducing memory with astype("category")
Optimizing numeric columns with float32 and int32
Comparing memory before and after optimization
