# CHAPTER 7:Data Cleaning and Preparation

- During the course of doing data analysis and modeling, a significant amount of time
is spent on data preparation: loading, cleaning, transforming, and rearranging. Such
tasks are often reported to take up 80% or more of an analyst’s time. Sometimes the
way that data is stored in files or databases is not in the right format for a particular
task. Many researchers choose to do ad hoc processing of data from one form to
another using a general-purpose programming language, like Python, Perl, R, or Java,
or Unix text-processing tools like sed or awk. Fortunately, pandas, along with the
built-in Python language features, provides you with a high-level, flexible, and fast set
of tools to enable you to manipulate data into the right form.
If you identify a type of data manipulation that isn’t anywhere in this book or
elsewhere in the pandas library, feel free to share your use case on one of the
Python mailing lists or on the pandas GitHub site. Indeed, much of the design and
implementation of pandas have been driven by the needs of real-world applications.

---

## 7.1 Handling Missing Data

- Missing data occurs commonly in many data analysis applications. One of the goals
of pandas is to make working with missing data as painless as possible.

- [[Filtering Out Missing Data]]

- There are a few ways to filter out missing data. While you always have the option to
do it by hand using pandas.isna and Boolean indexing, dropna can be helpful. On a
Series, it returns the Series with only the nonnull data and index values

- [[Filling In Missing Data]]

- Rather than filtering out missing data (and potentially discarding other data along
with it), you may want to fill in the “holes” in any number of ways. For most
purposes, the fillna method is the workhorse function to use. Calling fillna with a
constant replaces missing values with that value

---

## 7.2 Data Transformation

- [[Transforming Data Using a Function or Mapping]]

- For many datasets, you may wish to perform some transformation based on the
values in an array, Series, or column in a DataFrame. 

- [[Replacing Values]]

- Filling in missing data with the fillna method is a special case of more general value
replacement. As you’ve already seen, map can be used to modify a subset of values
in an object, but replace provides a simpler and more flexible way to do so

- [[Renaming Axis Indexes]]

- Like values in a Series, axis labels can be similarly transformed by a function or
mapping of some form to produce new, differently labeled objects. You can also
modify the axes in place without creating a new data structure.

- [[Discretization and Binning]]

- Continuous data is often discretized or otherwise separated into "bins" for analysis.

- [[Detecting and Filtering Outliers]]

- Filtering or transforming outliers is largely a matter of applying array operations.

- [[Permutation and Random Sampling]]

- Permuting (randomly reordering) a Series or the rows in a DataFrame is possible
using the numpy.random.permutation function. Calling permutation with the length
of the axis you want to permute produces an array of integers indicating the new
ordering

- [[Computing Indicator/Dummy Variables]]

- Another type of transformation for statistical modeling or machine learning applica
tions is converting a categorical variable into a dummy or indicator matrix. If a col
umn in a DataFrame has k distinct values, you would derive a matrix or DataFrame
with k columns containing all 1s and 0s. pandas has a pandas.get_dummies function
for doing this, though you could also devise one yourself.

---

## 7.3 Extension Data Types

- pandas was originally built upon the capabilities present in NumPy, an array comput
ing library used primarily for working with numerical data. Many pandas concepts,
such as missing data, were implemented using what was available in NumPy while
trying to maximize compatibility between libraries that used NumPy and pandas
together.
Building on NumPy led to a number of shortcomings, such as:

•Missing data handling for some numerical data types, such as integers and Boo‐•
leans, was incomplete. As a result, when missing data was introduced into such
data, pandas converted the data type to float64 and used np.nan to represent
null values. This had compounding effects by introducing subtle issues into many
pandas algorithms.

•Datasets with a lot of string data were computationally expensive and used a lot •
of memory.

• Some data types, like time intervals, timedeltas, and timestamps with time zones, •
could not be supported efficiently without using computationally expensive
arrays of Python objects.

---

## 7.4 String Manipulation

- Python has long been a popular raw data manipulation language in part due to its
ease of use for string and text processing. Most text operations are made simple
with the string object’s built-in methods. For more complex pattern matching and
text manipulations, regular expressions may be needed. pandas adds to the mix by
enabling you to apply string and regular expressions concisely on whole arrays of
data, additionally handling the annoyance of missing data.

- [[Python Built-In String Object Methods]]

- In many string munging and scripting applications, built-in string methods are
sufficient. As an example, a comma-separated string can be broken into pieces with
split

- [[Regular Expressions]]
- Regular expressions provide a flexible way to search or match (often more complex)
string patterns in text. A single expression, commonly called a regex, is a string
formed according to the regular expression language. Python’s built-in re module is
responsible for applying regular expressions to strings

- [[String Functions in pandas]]

- Cleaning up a messy dataset for analysis often requires a lot of string manipulation.

---

## 7.5 Categorical Data

- [[Background and Motivation]]

- Frequently, a column in a table may contain repeated instances of a smaller set of
distinct values. We have already seen functions like unique and value_counts, which
enable us to extract the distinct values from an array and compute their frequencies,
respectively

- [[Categorical Extension Type in pandas]]

- pandas has a special Categorical extension type for holding data that uses the
integer-based categorical representation or encoding. This is a popular data compres
sion technique for data with many occurrences of similar values and can provide
significantly faster performance with lower memory use, especially for string data.

- [[Computations with Categoricals]]

- Using Categorical in pandas compared with the nonencoded version (like an array
of strings) generally behaves the same way. Some parts of pandas, like the groupby
function, perform better when working with categoricals. There are also some func
tions that can utilize the ordered flag.

- [[Categorical Methods]]

- Series containing categorical data have several special methods similar to the Ser
ies.str specialized string methods. This also provides convenient access to the
categories and codes.