# CHAPTER 13:Data Analysis Examples

---

## 13.1 Bitly Data from 1.USA.gov

- [[Counting Time Zones in Pure Python]]

- Just looking at the first 10 time zones, we see that some of them are unknown (empty
string). You can filter these out also, but I’ll leave them in for now. Next, to produce
counts by time zone, I’ll show two approaches: a harder way (using just the Python
standard library) and a simpler way (using pandas). One way to do the counting is to
use a dictionary to store counts while we iterate through the time zones

- [[Counting Time Zones with pandas]]

- You can create a DataFrame from the original set of records by passing the list of
records to pandas.DataFrame.We can look at some basic information about this new DataFrame, such as column
names, inferred column types, or number of missing values, using frame.info()

---

## 13.2 MovieLens 1M Dataset

- [[Measuring Rating Disagreement]]

- Suppose you wanted to find the movies that are most divisive between male and
female viewers. One way is to add a column to mean_ratings containing the differ
ence in means, then sort by that:

---

## 13.3 US Baby Names 1880–2010

---

## 13.4 USDA Food Database