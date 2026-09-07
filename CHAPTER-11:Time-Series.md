# CHAPTER 11:Time Series

---

## 11.1 Date and Time Data Types and Tools

- The Python standard library includes data types for date and time data, as well as
calendar-related functionality. The datetime, time, and calendar modules are the
main places to start. The datetime.datetime type, or simply datetime, is widely
used

- [[Converting Between String and Datetime]]

- You can format datetime objects and pandas Timestamp objects, which I’ll introduce
later, as strings using str or the strftime method, passing a format specification

---


## 11.2 Time Series Basics

- A basic kind of time series object in pandas is a Series indexed by timestamps, which
is often represented outside of pandas as Python strings or datetime objects

- [[Indexing, Selection, Subsetting]]

- Time series behaves like any other Series when you are indexing and selecting data
based on the label

- [[Time Series with Duplicate Indices]]

- In some applications, there may be multiple data observations falling on a particular
timestamp.

---

## 11.3 Date Ranges, Frequencies, and Shifting

- Generic time series in pandas are assumed to be irregular; that is, they have no fixed
frequency. For many applications this is sufficient. However, it’s often desirable to
work relative to a fixed frequency, such as daily, monthly, or every 15 minutes, even
if that means introducing missing values into a time series. Fortunately, pandas has
a full suite of standard time series frequencies and tools for resampling inferring frequencies, and generating fixed-frequency date ranges.

- [[Generating Date Ranges]]

- While I used it previously without explanation, pandas.date_range is responsible
for generating a DatetimeIndex with an indicated length according to a particular
frequency

- [[Frequencies and Date Offsets]]

- Frequencies in pandas are composed of a base frequency and a multiplier. Base
frequencies are typically referred to by a string alias, like "M" for monthly or "H" for
hourly. For each base frequency, there is an object referred to as a date offset

- [[Shifting (Leading and Lagging) Data]]

- Shifting refers to moving data backward and forward through time. Both Series and
DataFrame have a shift method for doing naive shifts forward or backward, leaving
the index unmodified

---

## 11.4 Time Zone Handling

- Working with time zones can be one of the most unpleasant parts of time series
manipulation. As a result, many time series users choose to work with time series in
coordinated universal time or UTC, which is the geography-independent international
standard. Time zones are expressed as offsets from UTC; for example, New York is
four hours behind UTC during daylight saving time (DST) and five hours behind the
rest of the year.

- [[Time Zone Localization and Conversion]]

- By default, time series in pandas are time zone naive.

- [[Operations with Time Zone-Aware Timestamp Objects]]

- Similar to time series and date ranges, individual Timestamp objects similarly can
be localized from naive to time zone-aware and converted from one time zone to
another

- [[Operations Between Different Time Zones]]

- If two time series with different time zones are combined, the result will be UTC.
Since the timestamps are stored under the hood in UTC, this is a straightforward
operation and requires no conversion

---

## 11.5 Periods and Period Arithmetic

- Periods represent time spans, like days, months, quarters, or years. The pan
das.Period class represents this data type, requiring a string or integer and a sup
ported

- [[Period Frequency Conversion]]

- Periods and PeriodIndex objects can be converted to another frequency with their
asfreq method.

- [[Quarterly Period Frequencies]]

- Quarterly data is standard in accounting, finance, and other fields. Much quarterly
data is reported relative to a fiscal year end, typically the last calendar or business day
of one of the 12 months of the year. Thus, the period 2012Q4 has a different meaning
depending on fiscal year end. pandas supports all 12 possible quarterly frequencies as
Q-JAN through Q-DEC

- [[Converting Timestamps to Periods (and Back)]]

- Series and DataFrame objects indexed by timestamps can be converted to periods
with the to_period method

- [[Creating a PeriodIndex from Arrays]]

- Fixed frequency datasets are sometimes stored with time span information spread
across multiple columns. 

---

## 11.6 Resampling and Frequency Conversion

- Resampling refers to the process of converting a time series from one frequency
to another. Aggregating higher frequency data to lower frequency is called downsam
pling, while converting lower frequency to higher frequency is called upsampling.
Not all resampling falls into either of these categories pandas objects are equipped with a resample method, which is the workhorse func
tion for all frequency conversion. resample has a similar API to groupby; you call
resample to group the data, then call an aggregation function

- [[Downsampling]]

- Downsampling is aggregating data to a regular, lower frequency. The data you’re
aggregating doesn’t need to be fixed frequently; the desired frequency defines bin
edges that are used to slice the time series into pieces to aggregate. 

- [[Upsampling and Interpolation]]

- Upsampling is converting from a lower frequency to a higher frequency, where no
aggregation is needed.

- [[Resampling with Periods]]

- Resampling data indexed by periods is similar to timestamps

- [[Grouped Time Resampling]]

- For time series data, the resample method is semantically a group operation based on
a time intervalization.

---

## 11.7 Moving Window Functions

- An important class of array transformations used for time series operations are
statistics and other functions evaluated over a sliding window or with exponentially
decaying weights. This can be useful for smoothing noisy or gappy data. I call these
moving window functions, even though they include functions without a fixed-length
window like exponentially weighted moving average. Like other statistical functions,
these also automatically exclude missing data.

- [[Exponentially Weighted Functions]]

- An alternative to using a fixed window size with equally weighted observations is
to specify a constant decay factor to give more weight to more recent observations.
There are a couple of ways to specify the decay factor. A popular one is using a span, which makes the result comparable to a simple moving window function with
window size equal to the span.
Since an exponentially weighted statistic places more weight on more recent observa
tions, it “adapts” faster to changes compared with the equal-weighted version.

- [[Binary Moving Window Functions]]

- Some statistical operators, like correlation and covariance, need to operate on two
time series.

- [[User-Defined Moving Window Functions]]

- The apply method on rolling and related methods provides a way to apply an array
function of your own creation over a moving window. The only requirement is that
the function produce a single value (a reduction) from each piece of the array. 