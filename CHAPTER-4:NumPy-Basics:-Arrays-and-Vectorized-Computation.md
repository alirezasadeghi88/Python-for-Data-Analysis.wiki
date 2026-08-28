# CHAPTER 4:NumPy Basics: Arrays and Vectorized Computation

- Numpy is one of the most important libraries for numerical calculations.Many computational packages providing
scientific functionality use NumPy’s array objects as one of the standard interface
lingua francas for data exchange. Much of the knowledge about NumPy that I cover is
transferable to pandas as well.
Here are some of the things you’ll find in NumPy:
•

• ndarray, an efficient multidimensional array providing fast array-oriented arith
metic operations and flexible broadcasting capabilities
•

• Mathematical functions for fast operations on entire arrays of data without hav
ing to write loops
•

• Tools for reading/writing array data to disk and working with memory-mapped
files
•

• Linear algebra, random number generation, and Fourier transform capabilities
•

• A C API for connecting NumPy with libraries written in C, C++, or FORTRAN

## 4.1 The NumPy ndarray: A Multidimensional Array Object

- One of the key features of NumPy is its N-dimensional array object, or ndarray, which is a fast, flexible container for large datasets in Python. Arrays enable you to perform mathematical operations on whole blocks of data using similar syntax to the equivalent operations between scalar elements.

- [[Creating ndarrays]]

- The easiest way to create an array is to use the array function. This accepts any sequence-like object (including other arrays) and produces a new NumPy array containing the passed data.

- [[Data Types for ndarrays]]

- The data type or dtype is a special object containing the information (or metadata, data about data) the ndarray needs to interpret a chunk of memory as a particular type of data

- [[Arithmetic with NumPy Arrays]]

- We can perform batch operations on data with arrays without using a for loop.Any arithmetic operations between equal-size arrays apply the operation element-wise

- [[Basic Indexing and Slicing]]

- [[Fancy Indexing]]

- Fancy indexing is a term adopted by NumPy to describe indexing using integer arrays.

- [[Transposing Arrays and Swapping Axes]]

- Transposing is a special form of reshaping that similarly returns a view on the
underlying data without copying anything.

## 4.2 Pseudorandom Number Generation

- The numpy.random module supplements the built-in Python random module with
functions for efficiently generating whole arrays of sample values from many kinds of
probability distributions.

## 4.3 Universal Functions: Fast Element-Wise Array
Functions

- A universal function, or ufunc, is a function that performs element-wise operations
on data in ndarrays. You can think of them as fast vectorized wrappers for simple
functions that take one or more scalar values and produce one or more scalar results.

## 4.4 Array-Oriented Programming with Arrays

- Using NumPy arrays enables you to express many kinds of data processing tasks as
concise array expressions that might otherwise require writing loops. This practice
of replacing explicit loops with array expressions is referred to by some people
as vectorization. In general, vectorized array operations will usually be significantly
faster than their pure Python equivalents, with the biggest impact in any kind of
numerical computations.

- [[Mathematical and Statistical Methods]]

- A set of mathematical functions that compute statistics about an entire array or
about the data along an axis are accessible as methods of the array class. You can
use aggregations (sometimes called reductions) like sum, mean, and std (standard
deviation) either by calling the array instance method or using the top-level NumPy
function. 

- [[Methods for Boolean Arrays]]

- Boolean values are coerced to 1 (True) and 0 (False) in the preceding methods. Thus,
sum is often used as a means of counting True values in a Boolean array

- [[Sorting]]

- Like Python’s built-in list type, NumPy arrays can be sorted in place with the sort
method

- [[Unique and Other Set Logic]]

- NumPy has some basic set operations for one-dimensional ndarrays. A commonly
used one is numpy.unique, which returns the sorted unique values in an array

## 4.5 File Input and Output with Arrays
- NumPy is able to save and load data to and from disk in some text or binary formats.numpy.save and numpy.load are the two workhorse functions for efficiently saving and loading array data on disk. Arrays are saved by default in an uncompressed raw binary format with file extension .npy

## 4.6 Linear Algebra

- Linear algebra operations, like matrix multiplication, decompositions, determinants,
and other square matrix math, are an important part of many array libraries. Multi
plying two two-dimensional arrays with * is an element-wise product, while matrixmultiplications require using a function. Thus, there is a function dot, both an array method and a function in the numpy namespace, for matrix multiplication