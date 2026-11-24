
```
25
20
0
10
100.0 0.0 200.0 250.0 120.0
```

19. How do you call the squares function to compute the first five squares and store the result in a list numbers?

20. Write a function fill11 that fills all elements of a list with a given value. For example, the call fill11(scores, 10) should fill all elements of the list scores with the value 10.

21. Describe the purpose of the following function (assume randint has been imported from the random module):

```
def mystery(length, n):
    result = []
    for i in range(length) :
        result.append(randint(0, n))
    return result
```

22. Consider the following function that reverses a list:

```
def reverse(values):
    result = []
    for i in range(len(values)) :
        result.append(values[len(values) - 1 - i])
    return result
```

Suppose the reverse function is called with a list scores that contains the numbers 1, 4, and 9. What is the contents of scores after the function call?

23. Provide a trace diagram of the reverse function in Self Check 22 when called with a list that contains the values 1, 4, and 9.

Practice It Now you can try these exercises at the end of the chapter: R6.21, P6.8, P6.9.

## Call by Value and Call by Reference

We have told you that a Python function can never change the contents of a variable that was passed to it. If you call fun(var), then the contents of var is the same after the function as it was before. The reason is simple. When the function is called, the contents of var is copied into the corresponding parameter variable. When the function exits, the parameter variable is removed. At no point is the contents of var changed. Computer scientists refer to this call mechanism as "call by value".

Other programming languages, such as C++, support a mechanism, called "call by reference", that can change the arguments of a method call. You may sometimes hear that in Python "numbers are passed by value, lists are passed by reference". That is technically not quite correct. In Python, lists themselves are never passed as arguments; only their references are. Both numbers and list references are passed by value.

The confusion arises because a Python method can mutate the contents of a list when it receives a reference to it (see Figure 8). In Python, when you call fun(lst), the function can modify the contents of the list whose reference is stored in lst, but it cannot replace lst with a reference to a different list.

## Tuples

![](img/750b92790cdabe8df976962ba8bc905d_324_0.png)

Python provides a data type for immutable sequences of arbitrary data. A tuple is very similar to a list, but once created, its contents cannot be modified. A tuple is created by specifying its contents as a comma-separated sequence. You can enclose the sequence in parentheses.

A tuple is created as a comma-separated sequence enclosed in parentheses.

If you prefer, you can omit the parentheses: triple = 5, 10, 15

However, we prefer to use them for greater clarity.

You have already seen the use of a tuple with string formatting:

```
print('Enter a value between %d and %d.' % (low, high))
```

Here the tuple (low, high) is used to pass the collection of values that are to replace the format specifiers in the format string.

Many of the operations defined for a list can also be used with a tuple:

- Access an individual element of a tuple by position (element = tuple[1]).
- Obtain the number of elements in the tuple with the len function.
- Iterate over the elements of a tuple using loops.
- Test for members using the in and not in operators.

In fact, any list operation that does not modify the contents of the list can be used with a tuple. A tuple is simply an immutable version of a list.

In this book, we don't use tuples—we simply use lists, even if we never mutate them. But, as you can see in the special topics that follow, tuples can be very useful in Python functions.

## Functions with a Variable Number of Arguments

![](img/750b92790cdabe8df976962ba8bc905d_324_1.png)

In Python, it is possible to define functions that receive a variable number of arguments. For example, we can write a sum function that can compute the sum of any number of arguments:

```
a = sum(1, 3)      # Sets a to 4
b = sum(1, 7, 2, 9) # Sets b to 19
```

The modified sum method must be declared as

```
def sum(*values) :
```

The asterisk before the parameter variable indicates that the function can receive any number of arguments. The values parameter variable is actually a tuple that contains all arguments that were passed to the function. The function implementation traverses the values tuple and processes the elements:

```
def sum(*values) :
    total = 0
    for element in values :
        total = total + element
    return total
```

Because the parameter variable is a tuple, no arguments actually have to be passed to the function:

```
c = sum()   # Sets c to 0
```

A function can also be defined to receive a fixed number of arguments followed by a variable number of arguments:

```python
def studentGrades(idNum, name, *grades) :
```

In this example, the first two arguments are required and will be assigned to parameter variables `idNum` and `name`. Any remaining arguments will be stored in the `grades` tuple. When combined with fixed parameter variables, the tuple parameter variable must be the last one.

### Special Topic 6.6 Tuple Assignment

![](img/750b92790cdabe8df976962ba8bc905d_325_0.png)

In Python (but not in most other programming languages), you can assign to multiple variables in a single assignment statement:

(price, quantity) = (19.95, 12)

The left-hand side is a tuple of variables. Each variable in the tuple is assigned the corresponding element from the tuple on the right-hand side.

It is legal to omit the parentheses:

price, quantity = 19.95, 12

Most of the time, this isn't any more useful than the separate assignments

price = 19.95
quantity = 12

However, simultaneous assignment is a convenient shortcut for swapping two values:

(values[i], values[j]) = (values[j], values[i])

Of course, the assignment can't really be simultaneous. Behind the scenes, the values in the right-hand side are first stored in a temporary tuple, and then the tuple values are assigned.

### Special Topic 6.7 Returning Multiple Values with Tuples

![](img/750b92790cdabe8df976962ba8bc905d_325_1.png)

In Chapter 5, you learned that a function can only return a single value. It is common practice in Python, however, to use tuples to return multiple values. For example, suppose we define a function that obtains the date from the user as the integer values for the month, day, and year and returns the three values in a tuple.

```python
def readDate() :
    month = int(input("Enter a date: "))
    day = int(input("Enter a month: "))
    year = int(input("Enter a year: "))
    return (month, day, year)     # Returns a tuple.
```

When the function is called, you can assign the entire tuple to a variable:

date = readDate()

or you can use tuple assignment:

(month, day, year) = readDate()

Some people prefer to omit the parentheses, making it look as if the function really returned multiple values:

return month, day, year

Nevertheless, that's still a tuple.

## 6.5 Problem Solving: Adapting Algorithms

> By combining fundamental operations and algorithms, you can solve complex programming tasks.

In Sections 6.2 and 6.3, you were introduced to a number of fundamental list operations and algorithms. These operations and algorithms form the building blocks for many programs that process lists. In general, it is a good problem-solving strategy to have a repertoire of fundamental algorithms that you can combine and adapt.

Consider this example problem: You are given the quiz scores of a student and are asked to drop the lowest score.

We do not have a ready-made algorithm for this situation, but it is easy to combine two standard operations:

- Find the minimum.
- Remove it from the list.

For example, suppose we are given the list

| | [0] | [1] | [2] | [3] | [4] | [5] | [6] |
|---|---|---|---|---|---|---|---|
| | 8 | 7 | 8.5 | 9.5 | 7 | 4 | 10 |

The minimum is 4. After removing the minimum, we obtain:

| | [0] | [1] | [2] | [3] | [4] | [5] |
|---|---|---|---|---|---|---|
| | 8 | 7 | 8.5 | 9.5 | 7 | 10 |

This walkthrough demonstrates that our strategy works. If we aren't concerned about efficiency, we can stop now. However, as computer scientists deal with ever larger data sets, it is worth going beyond solutions that work and asking whether we can get the correct result more efficiently.

> You should be familiar with the implementation of fundamental algorithms so that you can adapt them.

This is where it is helpful to know how the library operations work. To remove a value, one must first find it, with a linear search (Section 6.3.5). That's exactly what the remove method does.

It is inefficient to determine the minimum and then make another pass through the list to find it again. If we remembered at which position the minimum occurred, we could simply call pop, and the inefficiency would be avoided.

We can adapt the algorithm for finding the minimum to yield the position. Here is the original algorithm:

```
smallest = values[0]
for i in range(1, len(values)) :
    if values[i] < smallest :
        smallest = values[i]
```

When we find the smallest value, we also want to update the position:

```
if values[i] < smallest :
    smallest = values[i]
    smallestPosition = i
```
