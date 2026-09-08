# CHAPTER 12:Introduction to Modeling Libraries in Python

---

## 12.1 Interfacing Between pandas and Model Code

- A common workflow for model development is to use pandas for data loading and
cleaning before switching over to a modeling library to build the model itself. An
important part of the model development process is called feature engineering in
machine learning. This can describe any data transformation or analytics that extract information from a raw dataset that may be useful in a modeling context. The data
aggregation and GroupBy tools we have explored in this book are used often in a
feature engineering context.
While details of "good" feature engineering are out of scope for this book, I will
show some methods to make switching between data manipulation with pandas and
modeling as painless as possible.

---

