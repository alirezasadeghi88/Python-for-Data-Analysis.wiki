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