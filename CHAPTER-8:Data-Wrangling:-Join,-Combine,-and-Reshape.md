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