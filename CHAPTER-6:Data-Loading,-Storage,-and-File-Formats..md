# CHAPTER 6:Data Loading, Storage, and File Formats.

- Reading data and making it accessible (often called data loading) is a necessary firstgoing to focus on data input and output using pandas, though there are numerous tools in other libraries to help with reading and writing data in various formats. Input and output typically fall into a few main categories: reading text files and other more efficient on-disk formats, loading data from databases, and interacting with network sources like web APIs.

---

## 6.1 Reading and Writing Data in Text Format

- pandas features a number of functions for reading tabular data as a DataFrame
object.

- [[Reading Text Files in Pieces]]

- When processing very large files or figuring out the right set of arguments to cor
rectly process a large file, you may want to read only a small piece of a file or iterate
through smaller chunks of the file.

- [[Writing Data to Text Format]]
- Data can also be exported to a delimited format

- [[Working with Other Delimited Formats]]

Its possible to load most forms of tabular data from disk using functions like pan
das.read_csv. In some cases, however, some manual processing may be necessary.
Its not uncommon to receive a file with one or more malformed lines that trip up
pandas.read_csv

- [[JSON Data]]
 
- JSON (short for JavaScript Object Notation) has become one of the standard formats
for sending data by HTTP request between web browsers and other applications. It
is a much more free-form data format than a tabular text form like CSV.

- [[XML and HTML: Web Scraping]]

- Python has many libraries for reading and writing data in the ubiquitous HTML and
XML formats. Examples include lxml, Beautiful Soup, and html5lib. While lxml is
comparatively much faster in general, the other libraries can better handle malformed
HTML or XML files.
pandas has a built-in function, pandas.read_html, which uses all of these libraries to
automatically parse tables out of HTML files as DataFrame objects.

---

## 6.2 Binary Data Formats

- One simple way to store (or serialize) data in binary format is using Python’s built-in
pickle module. pandas objects all have a to_pickle method that writes the data to
disk in pickle format

- [[Reading Microsoft Excel Files]]

- pandas also supports reading tabular data stored in Excel 2003 (and higher) files
using either the pandas.ExcelFile class or pandas.read_excel function. Internally,
these tools use the add-on packages xlrd and openpyxl to read old-style XLS and
newer XLSX files, respectively. These must be installed separately from pandas using
pip or conda

- [[Using HDF5 Format]]

- HDF5 is a respected file format intended for storing large quantities of scientific array
data. It is available as a C library, and it has interfaces available in many other lan
guages, including Java, Julia, MATLAB, and Python. The “HDF” in HDF5 stands for
hierarchical data format. Each HDF5 file can store multiple datasets and supporting
metadata. Compared with simpler formats, HDF5 supports on-the-fly compression
with a variety of compression modes, enabling data with repeated patterns to be
stored more efficiently. HDF5 can be a good choice for working with datasets that
don’t fit into memory, as you can efficiently read and write small sections of much
larger arrays.

---

## 6.3 Interacting with Web APIs

- Many websites have public APIs providing data feeds via JSON or some other format.

---

## 6.4 Interacting with Databases

In a business setting, a lot of data may not be stored in text or Excel files. SQL-based
relational databases (such as SQL Server, PostgreSQL, and MySQL) are in wide use,
and many alternative databases have become quite popular. The choice of database
is usually dependent on the performance, data integrity, and scalability needs of an
application.
pandas has some functions to simplify loading the results of a SQL query into a
DataFrame.