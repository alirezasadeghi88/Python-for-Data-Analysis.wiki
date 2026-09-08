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

## 12.2 Creating Model Descriptions with Patsy

- Patsy is a Python library for describing statistical models (especially linear models)
with a string-based “formula syntax,” which is inspired by (but not exactly the same
as) the formula syntax used by the R and S statistical programming languages. 

- [[Data Transformations in Patsy Formulas]]

- You can mix Python code into your Patsy formulas; when evaluating the formula, the
library will try to find the functions you use in the enclosing scope

- [[Categorical Data and Patsy]]

- Nonnumeric data can be transformed for a model design matrix in many different
ways When you use nonnumeric terms in a Patsy formula, they are converted to dummy
variables by default. If there is an intercept, one of the levels will be left out to avoid
collinearity

---

## 12.3 Introduction to statsmodels

-statsmodels is a Python library for fitting many kinds of statistical models, perform
ing statistical tests, and data exploration and visualization. statsmodels contains more
“classical” frequentist statistical methods, while Bayesian methods and machine learn
ing models are found in other libraries.
Some kinds of models found in statsmodels include:
• Linear models, generalized linear models, and robust linear models •
• Linear mixed effects models •
•Analysis of variance (ANOVA) methods •
•Time series processes and state space models •
•Generalized method of moments •

- [[Estimating Linear Models]]

- There are several kinds of linear regression models in statsmodels, from the more
basic (e.g., ordinary least squares) to more complex (e.g., iteratively reweighted least
squares).
Linear models in statsmodels have two different main interfaces: array based and
formula based. These are accessed through these API module imports

- [[Estimating Time Series Processes]]

- Another class of models in statsmodels is for time series analysis. Among these
are autoregressive processes, Kalman filtering and other state space models, and
multivariate autoregressive models.

---

## 12.4 Introduction to scikit-learn

- scikit-learn is one of the most widely used and trusted general-purpose Python
machine learning toolkits. It contains a broad selection of standard supervised and
unsupervised machine learning methods, with tools for model selection and evalua
tion, data transformation, data loading, and model persistence. These models can
be used for classification, clustering, prediction, and other common tasks. 