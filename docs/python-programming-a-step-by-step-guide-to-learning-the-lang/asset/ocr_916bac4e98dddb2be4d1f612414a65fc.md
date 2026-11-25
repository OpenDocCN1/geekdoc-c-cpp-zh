# Code 2.30 Illustration of tuple in Python

```
>>> t = (1, 'a', 3.14)
>>> print(t)
(1, 'a', 3.14)
```

You can access the elements of a tuple using indexing, just like with a list:

```
>>> t[1]
'a'
```

You can also slice a tuple, to get a new tuple with only a portion of the original tuple:

```
>>> t[1:]
('a', 3.14)
```

Tuples also support all of the common sequence operations, such as concatenation, repetition, and membership testing.

# Code 2.31 Illustration of tuple in Python

```
>>> t * 3
(1, 'a', 3.14, 1, 'a', 3.14, 1, 'a', 3.14)
>>> 3 in t
False
>>> t + (4, 5, 6)
(1, 'a', 3.14, 4, 5, 6)
```

Because tuples are immutable, you can be sure that the values in the tuple won't be changed accidentally.

# 2.9.6 Sets

In Python, a set is a collection of items that is unordered, changeable, and does not allow duplicates. Sets are written with curly braces, and the elements are separated by commas. Here's an example of how to create a set in Python:

# Code 2.32 Illustration of set in Python

```
# Create a set
fruits = {'apple', 'banana', 'mango'}
# Check the type of the object
print(type(fruits))
# Output: <class 'set'>
```