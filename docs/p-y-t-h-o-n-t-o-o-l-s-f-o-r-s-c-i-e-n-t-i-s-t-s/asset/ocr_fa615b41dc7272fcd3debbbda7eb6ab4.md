You can also _slice_ strings (and many other data types) using indexes. Slicing lets you chop a string into smaller pieces. For example, you might take the first three characters, the last two, the one in the middle, and so on.

To slice a string, enter endpoints that encompass the characters in which you’re interested. For example, to get the first three characters in PYTHON, enter the following:

```
In [90]: x[0:3]
Out[90]: 'PYT'
```

Note that you get the characters at indexes 0, 1, and 2, but not at index 3. When slicing, Python takes everything _up to_ but _not including_ the ending index.

Because the starting and ending indexes are used so often, Python provides a shorthand technique in which you leave off those indexes. Rerun the preceding code, omitting the 0:

```
In [91]: x[:3]
Out[91]: 'PYT'
```

To return the whole string, you can use just the colon:

```
In [92]: x[:]
Out[92]: 'PYTHON'
```

You can also take larger strides through the string by specifying a step size. The default step size is 1. If you want to start at the beginning and take every other character, add another colon followed by a step size of 2:

```
In [93]: x[::2]
Out[93]: 'PTO'
```

The extra colon is needed because we are using the syntax x[start:end:step]. When no values are provided, Python defaults to taking the starting and ending indexes, for convenience.

You can slice going forward or backward through a string. To slice in reverse, you use negative indexes. For example, if you just want the end part of a string, you can use negative indexes when slicing. To get the last character and the last three characters, respectively, enter:

```
In [94]: x[-1]
Out[94]: 'N'
```

```
In [95]: x[-3:]
Out[95]: 'HON'
```

Note that the “first” index in reverse is -1, not 0 as you might expect.