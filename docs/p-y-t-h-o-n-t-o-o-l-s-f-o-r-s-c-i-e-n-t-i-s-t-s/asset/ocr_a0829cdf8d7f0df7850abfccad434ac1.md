You can use these relationships to control what your program does. Here's an example using conditional statements, which we investigate in Chapter 10. This example compares the pH values of three samples to determine which is the most acidic:

```
```python
In [79]: sample1_pH = 1.6

In [80]: sample2_pH = 6.0

In [81]: sample3_pH = 7.8

In [82]: if sample1_pH < sample2_pH:
    ....:     print('Sample 1 is more acidic.')
    ....: else:
    ....:     print('Sample 2 is more acidic.')
Sample 1 is more acidic.
```
```

In the preceding example, the relational operators determine which statement is printed. You can also chain together comparisons for multiple variables, as demonstrated here:

```
```python
In [83]: sample1_pH < sample2_pH < sample3_pH

Out[83]: True
```
```

The `is` and `is not` operators check whether two objects share the same identity (in other words, point to the same object in memory). This is not the same as the equal to (`==`) and not equal to (`!=`) operators, that check equality. Let's look at an example:

```
```python
In [84]: x = 1_000_000

In [85]: y = 1_000_000

In [86]: x is y
Out[86]: True

In [87]: x is y
Out[87]: False
```
```

Because we assigned a large number to x and y, they are equal in value but are not the same object. If we use small values, however, they will be the same object due to Python's use of a startup memory cache, as discussed in "Chained Assignment and Internment" on page 205. For example:

```
```python
In [88]: a = 256

In [89]: b = 256

In [90]: a is b
Out[90]: True
```
```