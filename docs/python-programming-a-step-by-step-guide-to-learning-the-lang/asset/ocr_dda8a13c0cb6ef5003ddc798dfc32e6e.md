# Code 2.13 Illustration of variable in Python

```
>>> x, y = 10, 20
>>> x, y = (10, 20)
>>> (x, y) = 10, 20
>>> (x, y) = (10, 20)
```

Multiple assignments are often called “tuple unpacking” because it’s frequently used with tuples. But we can use multiple assignments with any iterable, not just tuples. Here we’re using it with a list:

# Code 2.13 Illustration of variable in Python

```
>>> x, y = [10, 20]
>>> x
10
>>> y
20
```

And with a string:

# Code 2.13 Illustration of a variable with a string in Python

```
>>> x, y = 'hi'
>>> x
'h'
>>> y
'i'
```

Here’s another example to demonstrate that multiple assignments works with any number of items and that it works with variables as well as objects we’ve just created:

# Code 2.14 Illustration of a variable in Python

```
>>> point = 10, 20, 30
>>> x, y, z = point
>>> print(x, y, z)
10 20 30
>>> (x, y, z) = (z, y, x)
>>> print(x, y, z)
30 20 10
```