A nice thing about lambda functions is that you can create them on the fly, without the need for a variable assignment. Just put the function in parentheses and add the arguments, also in parentheses, to the end:

```
In [59]: (lambda a, b: a * b)(6, 7)
Out[59]: 42
```

Lambda functions are often used in conjunction with the built-in filter() function to select particular elements from a sequence. The lambda function defines the filtering constraint that the filter() function then applies to the sequence. Here's an example in which we return all the numbers with a value less than 10 from a list:

```
In [60]: numbers = [5, 42, 26, 55, 12, 0, 99]
In [61]: filtered = filter(lambda x: x < 10, numbers)
In [62]: print(list(filtered))
[5, 0]
```

Note that you need to type cast the filtered object to another data type such as a list or tuple before you can print it.

Lambda functions are useful in data analysis when you need to pass a function as an argument to a data transformation function. They'll also save you the effort of typing full function definitions while preserving the readability of your code.

# Generators

A generator is a special routine for controlling the iteration behavior of a loop. It lets you generate a sequence one value at a time rather than all at once. Compare this to a regular function, which must create the entire sequence in memory before returning the result, regardless of the size of the sequence.

Generators use lazy evaluation, which means that they compute the value of an item only when invoked, without having to load everything in memory first. As a result, generator objects have a lower memory footprint than other iterables, such as lists.

Generators are useful when working with sequences large enough to occupy much (if not all) of your system's RAM. They're also a good choice when you need to use a sequence only once.

The most familiar generator is the built-in range() function, which you've used before. With range(), it doesn't matter for system memory if you set the upper limit to ten or a trillion, as each number is generated as it's needed, and then discarded.