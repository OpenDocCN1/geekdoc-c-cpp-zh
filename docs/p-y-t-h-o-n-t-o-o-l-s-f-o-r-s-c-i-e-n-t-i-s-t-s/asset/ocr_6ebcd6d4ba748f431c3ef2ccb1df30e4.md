Here's an example where a for loop uses range() to print five numbers:

```
In [39]: for i in range(5):
   ...:     print(i)
...
0
1
2
3
4
```

Note that 5 is not included in the output. This is because the function reads up to the stop value but doesn't include it. The block beneath the for statement is indented, just as in a while loop.

Here's an example using all three arguments (start, stop, step) in range() to print every other number from 1 to 6:

```
In [40]: for i in range(1, 6, 2):
   ...:     print(i)
...
1
3
5
```

Note that the i in the previous code is used by convention when iterating over a range of numbers. Any legal variable name (such as num or number) will work. An underscore (_) is preferred if you're using a linter to check your code; other names can sometimes trigger an unused variable warning.

You can use range() in conjunction with the len() function to obtain the endpoint for an arbitrarily sized sequence. Here's an example:

```
In [41]: my_list = ['a', 'b', 'c', 'd', 'e']
In [42]: for i in range(len(my_list)):
   ...:     print(my_list[i])
...
a
b
c
d
e
```

This code starts by assigning a list of letters to the my_list variable. In the following if statement, passing range() function the length of this list, as determined by the len() function, sets the number of iterations. With each iteration, the current value of i is used as an index for the list, and the corresponding letter is printed.

Although it works, this code isn't very Pythonic. Fortunately, you can use iterables directly in the for statement. Remember, iterables are objects that can return their items one at a time. These include sequence types like range, list, tuple, string, set, and more. As a result, you don't need to keep track of the iterable's size or use a running index. Here's the previous snippet