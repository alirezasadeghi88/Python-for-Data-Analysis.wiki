# CHAPTER 10:Data Aggregation and Group Operations

---

## 10.1 How to Think About Group Operations

- coined the term split-apply-combine for describing group operations. In the
first stage of the process, data contained in a pandas object, whether a Series, Data
Frame, or otherwise, is split into groups based on one or more keys that you provide.

- [[Iterating over Groups]]

- The object returned by groupby supports iteration, generating a sequence of 2-tuples
containing the group name along with the chunk of data.

- [[Selecting a Column or Subset of Columns]]

- Indexing a GroupBy object created from a DataFrame with a column name or array
of column names has the effect of column subsetting for aggregation

- [[Grouping with Dictionaries and Series]]

- Grouping information may exist in a form other than an array.

- [[Grouping with Functions]]

- Using Python functions is a more generic way of defining a group mapping compared
with a dictionary or Series. Any function passed as a group key will be called once
per index value (or once per column value if using axis="columns"), with the
return values being used as the group names.

- [[Grouping by Index Levels]]

- A final convenience for hierarchically indexed datasets is the ability to aggregate
using one of the levels of an axis index.

---

## 10.2 Data Aggregation

- Aggregations refer to any data transformation that produces scalar values from arrays.

---

## 10.3 Apply: General split-apply-combine

- The most general-purpose GroupBy method is apply, which is the subject of this
section. apply splits the object being manipulated into pieces, invokes the passed
function on each piece, and then attempts to concatenate the pieces.
Returning to the tipping dataset from before, suppose you wanted to select the top
five tip_pct values by group. First, write a function that selects the rows with the
largest values in a particular column

- [[Quantile and Bucket Analysis]]

 in particular pandas.cut
and pandas.qcut, for slicing data up into buckets with bins of your choosing, or by
sample quantiles. Combining these functions with groupby makes it convenient to
perform bucket or quantile analysis on a dataset. 

- [[Example: Filling Missing Values with Group-Specific Values]]

- When cleaning up missing data, in some cases you will remove data observations
using dropna, but in others you may want to fill in the null (NA) values using a
fixed value or some value derived from the data. fillna is the right tool to use

- [[Example: Random Sampling and Permutation]]

- Suppose you wanted to draw a random sample (with or without replacement) from a
large dataset for Monte Carlo simulation purposes or some other application. There
are a number of ways to perform the “draws”; here we use the sample method for
Series

- [[Example: Group Weighted Average and Correlation]]

- Under the split-apply-combine paradigm of groupby, operations between columns in
a DataFrame or two Series, such as a group weighted average, are possible.

---

## 10.4 Group Transforms and “Unwrapped” GroupBys

-There is
another built-in method called transform, which is similar to apply but imposes
more constraints on the kind of function you can use:
•
• It can produce a scalar value to be broadcast to the shape of the group.
•
• It can produce an object of the same shape as the input group.
•
• It must not mutate its input.

---

## 10.5 Pivot Tables and Cross-Tabulation

- A pivot table is a data summarization tool frequently found in spreadsheet programs
and other data analysis software. It aggregates a table of data by one or more keys,
arranging the data in a rectangle with some of the group keys along the rows and
some along the columns. Pivot tables in Python with pandas are made possible
through the groupby facility described in this chapter, combined with reshape opera
tions utilizing hierarchical indexing. DataFrame also has a pivot_table method, and there is also a top-level pandas.pivot_table function. In addition to providing a
convenience interface to groupby, pivot_table can add partial totals, also known as
margins.