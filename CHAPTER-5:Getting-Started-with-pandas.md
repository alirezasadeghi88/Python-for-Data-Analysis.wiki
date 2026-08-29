# CHAPTER 5:Getting Started with pandas

- Pandas is a tool that includes data structures and data manipulation tools designed to make data cleaning
and analysis fast and convenient in Python. pandas is often used in tandem with
numerical computing tools like NumPy and SciPy, analytical libraries like statsmo
dels and scikit-learn, and data visualization libraries like matplotlib. pandas adopts
significant parts of NumPy’s idiomatic style of array-based computing, especially
array-based functions and a preference for data processing without for loops.
While pandas adopts many coding idioms from NumPy, the biggestabout difference
is that pandas is designed for working with tabular or heterogeneous data. NumPy, by
contrast, is best suited for working with homogeneously typed numerical array data.

---

## 5.1 Introduction to pandas Data Structures

- [[Series]]

- A Series is a one-dimensional array-like object containing a sequence of values (of
similar types to NumPy types) of the same type and an associated array of data labels,
called its index. 

- [[DataFrame]]

- A DataFrame represents a rectangular table of data and contains an ordered, named
collection of columns, each of which can be a different value type (numeric, string,
Boolean, etc.). The DataFrame has both a row and column index; it can be thought of
as a dictionary of Series all sharing the same index.

- [[Index Objects]]

- pandas is Index objects are responsible for holding the axis labels (including a Data
Frame is column names) and other metadata (like the axis name or names). Any array
or other sequence of labels you use when constructing a Series or DataFrame is
internally converted to an Index

---

## 5.2 Essential Functionality

- [[Reindexing]]

- An important method on pandas objects is reindex, which means to create a new
object with the values rearranged to align with the new index.

- [[Dropping Entries from an Axis]]

- Dropping one or more entries from an axis is simple if you already have an index
array or list without those entries, since you can use the reindex method or .loc
based indexing. As that can require a bit of munging and set logic, the drop method
will return a new object with the indicated value or values deleted from an axis 

- [[Indexing, Selection, and Filtering]]

- Series indexing (obj[...]) works analogously to NumPy array indexing, except you
can use the Series’s index values instead of only integers.

- [[Arithmetic and Data Alignment]]

- pandas can make it much simpler to work with objects that have different indexes.
For example, when you add objects, if any index pairs are not the same, the respective
index in the result will be the union of the index pairs. 

- [[Function Application and Mapping]]

- [[Sorting and Ranking]]

- Sorting a dataset by some criterion is another important built-in operation. To sort
lexicographically by row or column label, use the sort_index method, which returns
a new, sorted object

---

## 5.3 Summarizing and Computing Descriptive Statistics

- pandas objects are equipped with a set of common mathematical and statistical meth
ods. Most of these fall into the category of reductions or summary statistics, methods
that extract a single value (like the sum or mean) from a Series, or a Series of values
from the rows or columns of a DataFrame. Compared with the similar methods
found on NumPy arrays, they have built-in handling for missing data. 