better support for editing multiple Python files and debugging. As you get more experienced writing Python programs, these might be more useful. For this book, we will primarily use the IPython shell. When we get into sections where a more graphical output is beneficial, we will switch to using Jupyter.

# ## Data Types and Collections

In any type of data science, data types become an important topic. Python has a rich data type system, which maps well to the rectangular data sets that we work with in CAS.

# ## Numeric Data Types

The most common data types that we use are integers, floating-point numbers, and character data. Python has objects for integers (int and long (in Python 2)) and floating-point values (float).

```
```
In [7]: type(100)
Out[7]: int
```
```

```
```
In [8]: type(1.0)
Out[8]: float
```
```

When you start working with the Pandas or NumPy packages, you might encounter some alternative implementations of numeric values. They work transparently as Python numeric values, so unless you are doing something more advanced, you don't need to be concerned about them.

```
```
In [9]: import pandas as pd
```
```

```
```
In [10]: ser = pd.Series([100, 200])
```
```

```
```
# Pandas and Numpy use custom numeric types
```
```

```
```
In [11]: type(ser[0])
Out[11]: numpy.int64
```
```

```
```
# They still work as normal numeric values though
```
```

```
```
In [12]: ser[0] + 1000
Out[12]: 1100
```
```

# ## Character Data Types

Python also has two different types of objects for character data that differ