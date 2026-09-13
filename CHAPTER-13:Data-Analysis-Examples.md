# CHAPTER 13:Data Analysis Examples

---

## 13.1 Bitly Data from 1.USA.gov

- [[Counting Time Zones in Pure Python]]

- Just looking at the first 10 time zones, we see that some of them are unknown (empty
string). You can filter these out also, but I’ll leave them in for now. Next, to produce
counts by time zone, I’ll show two approaches: a harder way (using just the Python
standard library) and a simpler way (using pandas). One way to do the counting is to
use a dictionary to store counts while we iterate through the time zones