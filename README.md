# 0211-list-and-pandas-go-on
about list
emptylist=

Python / Lists Practice
Learned about lists ([]) and common operations:
append(x) → add at the end
insert(i, x) → add at specific index
remove(x) → remove first occurrence
pop() → remove last element
sort() → sort ascending
reverse() → reverse order
print() → display the list
Understand how commands can be read and executed to manipulate a list.
Realized that practicing logic, classes, functions, and file handling is important before moving to bigger projects.
2️⃣ Pandas Practice
Loading CSV files from Google Drive:
Mounting Drive: drive.mount('/content/drive')
Reading CSV: pd.read_csv("file_path", encoding='latin1')
Inspecting data:
df.head() → first 5 rows
df.info() → column names, types, non-null counts
df.describe() → summary statistics for numeric columns
df.isnull().sum() → check missing values
df.duplicated().sum() → check duplicates
Column types:
Object type → usually text (like phone numbers)
Numeric types → int64, float64, used for calculations
Basic operations in pandas:
Accessing columns
Filtering rows
Creating new columns (e.g., Total Sales)
Sorting data
Grouping data (groupby)
3️⃣ Understanding describe()
count, mean, std, min, 25%, 50%, 75%, max
Helps identify outliers, averages, ranges
Can be done per column or for a subset of columns
Percentiles can be customized
4️⃣ Key insights
Python lists practice → helps with logic and control flow
Pandas → helps with data handling, cleaning, and analysis
Understanding data types is important before performing calculations
Using .describe() helps quickly explore numeric columns
Reading CSV from Google Drive requires correct path and encoding
You are ready to move on to filtering, grouping, and creating new columns for analysis
💡 Next steps suggestion:
Practice filtering, creating new columns, grouping, and sorting on your raw_sales_data.csv.
Explore columns one by one using .describe() and check for outliers or strange values.
Try calculating Total Sales, Discounted Price, or other new columns for practice.
