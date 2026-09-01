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