| Function | Description | Returns |
|---|---|---|
| zip(list1, list2, ...) | Returns an iterator of tuples, where the i-th tuple contains the i-th element from each of the input lists. | An iterator of tuples |
| filter(function, iterable) | Returns an iterator from elements of iterable for which the function returns true. | An iterator |
| map(function, iterable) | Applies function to all items of iterable and returns an iterator of the results. | An iterator |

# 5.2.6 List Comprehension

List comprehension is a concise way to create a new list in Python. Here is a table that explains the syntax and usage of list comprehension:

| Syntax | Description | Example |
|---|---|---|
| [expression for item in iterable] | Creates a new list by applying the expression to each item in the iterable | [x**2 for x in range(10)] creates a new list containing the squares of numbers 0-9 |
| [expression for item in iterable if condition] | Creates a new list by applying the expression to each item in the iterable that satisfies the condition | [x**2 for x in range(10) if x % 2 == 0] creates a new list containing the squares of even numbers 0-9 |
| [expression for item1 in iterable1 for item2 in iterable2] | Creates a new list by applying the expression to each item in the iterable1 and iterable2 | [x*y for x in range(3) for y in range(3)] creates a new list containing the product of every combination of numbers 0-2 |

List comprehension can be a useful tool when you need to create a new list based on some existing data or logic. It allows you to write more readable and efficient code, as it eliminates the need for explicit loops and temporary variables.

Note that list comprehension is not always the best choice, if the comprehension becomes too complex it might be better to use a for loop.

# 5.2.7 List Membership Test

In Python, you can use the in keyword to test if an element is present in a list. The membership test returns True if the element is in the list, and False otherwise. For example: