# CHAPTER 3:Built‐In Data Structures, Functions, and Files

## 3.1 Data Structures and Sequences

- [[Tuple]]

- A tuple is a fixed-length, immutable sequence of Python objects which, once assigned,
cannot be changed.

- [[List]]

- lists are variable length and their contents can be modified in place. Lists are mutable.

- [[Dictionary]]

- The dictionary or dict may be the most important built-in Python data structure.A dictionary stores a collection of key-value pairs, where key and
value are Python objects. Each key is associated with a value so that a value can be conveniently retrieved, inserted, modified, or deleted given a particular key.

- [[Set]]

- A set is an unordered collection of unique elements.A set can be created in two ways: via the set function or via a set literal with curly braces

- [[Built-In Sequence Functions]]

1 enumerate:

- Its common when iterating over a sequence to want to keep track of the index of the
current item.

2 sorted:

- The sorted function returns a new sorted list from the elements of any sequence

3 zip:

- zip "pairs" up the elements of a number of lists, tuples, or other sequences to create a
list of tuples

- [[List, Set, and Dictionary Comprehensions]]

- They allow you to concisely form a new list by filtering the elements of a collection, transforming the elements passing the filter into one concise expression.

## 3.2 Functions

- Functions are the primary and most important method of code organization and reuse in Python. As a rule of thumb, if you anticipate needing to repeat the same or very similar code more than once, it may be worth writing a reusable function.Each function can have positional arguments and keyword arguments Keyword argu ments are most commonly used to specify default values or optional arguments.

- [[Namespaces, Scope, and Local Functions]]

- Functions can access variables created inside the function as well as those outside the function in higher (or even global) scopes. An alternative and more descriptive name describing a variable scope in Python is a namespace. Any variables that are assigned within a function by default are assigned to the local namespace. The local namespace is created when the function is called and is immediately populated by the function’s arguments. After the function is finished, the local namespace is destroyed (with some exceptions that are outside the purview of this chapter).

- [[Returning Multiple Values]]

- In this feature, we can return multiple values ​​in a simple way.

- [[Functions Are Objects]]
- In Python we can express structures easily.

- [[Anonymous (Lambda) Functions]]

- Python has support for so-called anonymous or lambda functions, which are a way
of writing functions consisting of a single statement, the result of which is the return
value. They are defined with the lambda keyword, which has no meaning other than
"we are declaring an anonymous function"

- [[Generators]]

- Many objects in Python support iteration, such as over objects in a list or lines in a file. This is accomplished by means of the iterator protocol, a generic way to make objects iterable

- [[Errors and Exception Handling]]


## 3.3 Files and the Operating System

- [[Bytes and Unicode with Files]]
