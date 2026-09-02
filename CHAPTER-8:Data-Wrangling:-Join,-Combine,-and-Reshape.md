# CHAPTER 8:Data Wrangling: Join, Combine, and Reshape

---

## 8.1 Hierarchical Indexing

- Hierarchical indexing is an important feature of pandas that enables you to have
multiple (two or more) index levels on an axis. Another way of thinking about it
is that it provides a way for you to work with higher dimensional data in a lower
dimensional form.

- [[Reordering and Sorting Levels]]

- At times you may need to rearrange the order of the levels on an axis or sort the data
by the values in one specific level. The swaplevel method takes two level numbers
or names and returns a new object with the levels interchanged (but the data is
otherwise unaltered)

- [[Summary Statistics by Level]]

- Many descriptive and summary statistics on DataFrame and Series have a level
option in which you can specify the level you want to aggregate by on a particular
axis.

- [[Indexing with a DataFrame is columns]]
- It's not unusual to want to use one or more columns from a DataFrame as the
row index; alternatively, you may wish to move the row index into the DataFrame’s
columns.

## 8.2 Combining and Merging Datasets
- Data contained in pandas objects can be combined in a number of ways:

pandas.merge
- Connect rows in DataFrames based on one or more keys. This will be familiar
to users of SQL or other relational databases, as it implements database join
operations.

pandas.concat
- Concatenate or "stack" objects together along an axis.

combine_first
- Splice together overlapping data to fill in missing values in one object with values
from another.

- [[Database-Style DataFrame Joins]]

- Merge or join operations combine datasets by linking rows using one or more keys.
These operations are particularly important in relational databases (e.g., SQL-based).
The pandas.merge function in pandas is the main entry point for using these algo
rithms on your data.

- [[Merging on Index]]

- In some cases, the merge key(s) in a DataFrame will be found in its index (row
labels). In this case, you can pass left_index=True or right_index=True (or both) to
indicate that the index should be used as the merge key.

- [[Concatenating Along an Axis]]

- Another kind of data combination operation is referred to interchangeably as concat
enation or stacking. NumPy's concatenate function can do this with NumPy arrays.

- [[Combining Data with Overlap]]

- There is another data combination situation that can’t be expressed as either a merge
or concatenation operation. You may have two datasets with indexes that overlap in
full or in part.

---

## 8.3 Reshaping and Pivoting

- [[Reshaping with Hierarchical Indexing]]

- Hierarchical indexing provides a consistent way to rearrange data in a DataFrame.
There are two primary actions:

stack
- This "rotates" or pivots from the columns in the data to the rows.

unstack
- This pivots from the rows into the columns.

- [[Pivoting “Long” to “Wide” Format]]

- A common way to store multiple time series in databases and CSV files is what
is sometimes called long or stacked format. In this format, individual values are
represented by a single row in a table rather than multiple values per row.