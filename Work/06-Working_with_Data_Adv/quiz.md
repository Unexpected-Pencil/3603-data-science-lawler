# 📝 Quiz: 06 - Working with Data (Advanced)

47 questions covering Pandas Series/DataFrames, loading/exploring data, indexing/selection, cleaning, column operations, sorting/filtering/searching, grouping and combining tables, and a "going further" bonus. Mix of multiple choice, true/false, code-tracing, and short answer.

Try every question on your own first — the Answer Key is at the bottom, no peeking. If you're using an AI tutor, paste in *your answer* and ask it to check your reasoning rather than asking it to solve the question first.

---

## Section A — Series and DataFrames

**1.** (Short Answer) What's the difference between a Pandas `Series` and a `DataFrame`?
A Series is a 1-D labeled array of a single dtype. A DataFrame is a 2-D table whose columns are Series sharing one index.

**2.** (Code Tracing) What prints?
```python
s = pd.Series({'a': 1, 'b': 2})
print(s['a'])
```
1

**3.** (Short Answer) What does `df.shape` return?
A tuple (number of rows, number of columns).

**4.** (Short Answer) If you add two `Series` together and one has a label the other doesn't, what happens at that label?
Pandas aligns on labels, so the result at that label is NaN.

**5.** (Short Answer) You have a list of dictionaries, one per student (the way you stored records in Module 03b). What does `pd.DataFrame(that_list)` turn each dictionary into?
Each dictionary becomes one row, and the dictionary keys become the column names.

**6.** (Code Tracing) What prints?
```python
scores = pd.Series([70, 95, 88])
print(scores[scores > 80].tolist())
```
[95, 88]
---

## Section B — Loading and Exploring Data

**7.** (Multiple Choice) Which method shows summary statistics (mean, std, min/max) for numeric columns?
A) `.head()`  B) `.columns`  C) `.describe()`  D) `.shape`
C

**8.** (Short Answer) What's the difference between what `.head()` and `.info()` each tell you about a DataFrame?
.head() shows the first few actual rows, and .info() shows structure; the column names, non-null counts, dtypes, row count, and memory usage.

**9.** (Short Answer) How do you count how many missing values are in *each column* of a DataFrame?
df.isna().sum()

**10.** (Short Answer) What do `df.duplicated().sum()` and `df['col'].value_counts(dropna=False)` each tell you?
df.duplicated().sum() is the number of fully duplicated rows. df['col'].value_counts(dropna=False) is the count of each unique value in the column, including NaN.

**11.** (Short Answer) Titanic's `Age` column holds whole numbers, but its dtype is `float64`. Why?
NaN is a float, and a standard integer dtype can't hold missing values, so Pandas stores the column as float64.
---

## Section C — Indexing and Selection

**12.** (Short Answer) What's the difference between `.loc[]` and `.iloc[]`?
.loc selects by label. .iloc selects by integer position.

**13.** (Short Answer) Is `df.loc[0:4]` inclusive or exclusive of row `4`? What about `df.iloc[0:4]` and position `4`?
df.loc[0:4] includes label 4 (5 rows). df.iloc[0:4] excludes position 4 (4 rows).

**14.** (Short Answer) What symbols does Pandas require for combining conditions when filtering a DataFrame (instead of the `and`/`or` keywords)?
&, |

**15.** (Short Answer) What does `df[df['Age'] < 10]` return?
The rows where Age is under 10.

**16.** (Short Answer) Rewrite `df[(df['Embarked'] == 'C') | (df['Embarked'] == 'Q')]` using `.isin()`. Does `df['Age'].between(13, 19)` include ages 13 and 19?
df[df['Embarked'].isin(['C', 'Q'])]. Yes

**17.** (Multiple Choice) Which one returns a `DataFrame` rather than a `Series`?
A) `df['Age']`  B) `df[['Age']]`  C) `df.Age`  D) `df.loc[0]`
B

**18.** (Short Answer) After `by_id = df.set_index('PassengerId')`, what does `by_id.loc[2]` select, and how is that different from `df.loc[2]`?
by_id.loc[2] selects the row whose PassengerId is 2. df.loc[2] selects the row with index label 2

**19.** (Code Tracing) After `by_id = titanic.set_index('PassengerId')`, do `by_id.loc[3]` and `by_id.iloc[3]` select the same passenger? Why or why not?
No. .loc[3] means the passenger with PassengerId 3. .iloc[3] means the 4th row by position, which is PassengerId 4.

**20.** (Short Answer) Write a filter for passengers who did **not** board at Southampton (`'S'`), using `~` and `.isin()`.
df[~df['Embarked'].isin(['S'])]

**21.** (Short Answer) What's wrong with `df[df['Age'] < 10]['child'] = True`, and what should you write instead?
The first step returns a temporary copy, so the assignment doesn't change df. It should be df.loc[df['Age'] < 10, 'child'] = True.
---

## Section D — Cleaning

**22.** (Short Answer) What's the difference between `.dropna()` and `.fillna()`?
dropna() removes rows or columns containing missing values. .fillna() replaces missing values with a value you choose.

**23.** (Short Answer) What does `pd.to_numeric(col, errors='coerce')` do to a value like `'ninety'` in that column?
It becomes NaN.

**24.** (True/False) `NaN` and an empty string `""` are always treated identically by `.isnull()`.
False

**25.** (Short Answer) Two rows have the same `order_id` but different `amount`s. Does `df.drop_duplicates()` remove one of them? What would you write to keep only the last row for each `order_id`?
No, the rows do not hace the same amount, so they aren't full-row duplicates. Use df.drop_duplicates(subset='order_id', keep='last').

**26.** (Short Answer) A survey stores missing ages as `-1`. Why is that a problem for `df['age'].mean()`, and how do you fix it?
-1 is treated as a real age and drags the mean down. Make it NAN first with df['age'] = df['age'].replace(-1, np.nan)

**27.** (Short Answer) A date column holds `'2022-01-01'`, `'2022/03/01'`, and `'April 5, 2022'`. Why can `pd.to_datetime(col, errors='coerce')` turn two perfectly valid dates into `NaT`, and how do you fix it?
Pandas may decides to follow one format from the first value and treat any date that doesn't match it as invalid, so those become NaT. format = 'mixed' allows for multiple formats to work.

**28.** (Short Answer) Why does `.astype('int64')` fail on a column with missing values, while `.astype('Int64')` works?
NumPy int64 can't represent missing values. Pandas' nullable Int64 can, storing them as pd.NA.

**29.** (Short Answer) Before deleting rows with a repeated `order_id`, why would you look at `df[df.duplicated(subset=['order_id'], keep=False)]` first?
That lets you inspect the rows side by side and decide whether they're true duplicates or conflicting records before deleting anything.
---

## Section E — Column Operations, Sorting, Filtering, and Searching

**30.** (Short Answer) How do you create a new column that's the sum of two existing numeric columns?
df['total'] = df['a'] + df['b']

**31.** (Short Answer) What does `.apply()` do that you could also do with a `for` loop over rows — and why is `.apply()` usually preferred?
.apply() runs a function on every element, row, or column and returns the results, which is what a loop would do. Because its faster than using a loop and already formated for data frames.

**32.** (Short Answer) What does `ascending=False` do inside `df.sort_values(by='score', ascending=False)`?
Orders the output by highest to lowest

**33.** (Short Answer) What's the main advantage of `.query()` over bracket-based boolean filtering (`df[df['col'] > 5]`)?
It's more readable

**34.** (Code Tracing) `bonus` is a brand-new column. What value do the rows with `score >= 80` get in it?
```python
df.loc[df['score'] < 80, 'bonus'] = 5
NAN
```

**35.** (Short Answer) To compute `price * qty` for every row, why should you write `df['price'] * df['qty']` instead of looping with `.iterrows()`? When *is* a loop (preferably `.itertuples()`) the right tool?
It's much faster and shorter. .iterrows() is slow and builds a Series per row. A loop (preferably .itertuples()) is right when each row needs logic that can't be vectorized.

**36.** (Short Answer) What do `case=False` and `na=False` each do in `df['name'].str.contains('an', case=False, na=False)`?
case=False ignores upper/lower case when matching. na=False treats missing values as False instead of NaN.

**37.** (Code Tracing) A student has `math = 95` and `average = 91`. What is their `award` after these three lines, and what would it be if the last two lines were swapped?
```python
df['award'] = 'None'
df.loc[df['average'] >= 85, 'award'] = 'Honor Roll'
df.loc[df['math'] >= 90, 'award'] = 'Math Star'
```
Math Star

**38.** (Short Answer) What does `pd.cut(df['score'], bins=[0, 70, 90, 101], labels=['Low', 'Mid', 'High'], right=False)` do, and why is it usually better than `.apply()` with an `if`/`elif` function for the same job?
It sorts scores into labeled bins: 0 to under 70 is Low, 70 to under 90 is Mid, and 90 to under 101 is High. right=False makes the left edge inclusive and the right exclusive. It's better than apply with if/elif because it's vectorized and the bin edges are declared in one visible place, with no function to write.
**39.** (Short Answer) What's the difference between `df.query('math_score >= minimum')` and `df.query('math_score >= @minimum')`?
@ minimum is a python value, without it is interpreted as a column name

**40.** (Code Tracing) What does each line return, and why are they different?
```python
books = pd.Series(['C++ Primer', 'C Programming'])
books.str.contains('C++').tolist()
books.str.contains('C++', regex=False).tolist()
The first treats + as a regex quantifier, so the pattern isn't a literal "C++". It means roughly "one or more C", which matches both titles ([True, True]). With regex=False the text is matched literally, giving [True, False].
```

---

## Section F — Grouping and Combining

**41.** (Code Tracing) What does this return?
```python
df = pd.DataFrame({'team': ['A', 'B', 'A', 'B'], 'points': [10, 4, 20, 6]})
df.groupby('team')['points'].mean()
```
A: 15, B: 5

**42.** (Short Answer) Write a `groupby` with `.agg()` that gives, for each `team`, the number of rows and the total `points`, as columns named `games` and `total`.
df.groupby('team').agg(games=('points', 'size'), total=('points', 'sum'))

**43.** (Short Answer) When would you use `pd.concat()` instead of `.merge()`? What does `ignore_index=True` do?
Use concat to stack tables with the same columns on top of each other. Merge to joins tables on matching key values. ignore_index=True discards the old indexes and renumbers the result 0, 1, 2,...

**44.** (Short Answer) In `orders.merge(prices, on='product_id', how='left')`, what happens to an order whose `product_id` isn't in `prices`? What would `how='inner'` do instead? And why does a merge on state codes fail when one table uses `'tx'` and the other uses `'TX'`?
With how='left', the order is kept and the columns from prices are NaN. With how='inner', that order is dropped. 'tx' and 'TX' don't match because string comparison is case-sensitive.

**45.** (Short Answer) In Titanic, `groupby('Pclass').size()` gives 216 for 1st class, but `groupby('Pclass')['Age'].count()` gives 186. Why are they different?
size() counts all rows in each group, while count() counts only non-null values. The 30-row difference is passengers in 1st class with missing Age.

**46.** (Short Answer) `purchases` has 6 rows. After `purchases.merge(buyers, on='buyer_id', how='left')`, it has 8. What probably happened, and how can `validate=` protect you?
buyers probably has duplicate buyer_ids, so some purchases matched more than one buyer row and were duplicated. Using validate='many_to_one' makes Pandas raise a MergeError if the keys in buyers aren't unique.
---

## Section G — Going Further (Bonus)

**47.** (Short Answer) What do the `usecols` and `nrows` arguments to `pd.read_csv()` do, and when would you reach for them?
usecols loads only the listed columns, and nrows reads only the first n rows. Use them with large files to save memory and time, or to quickly peek at a file's structure before loading all of it.
