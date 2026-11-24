# 1.1.2 Tutorial Two: Lists (20 Minutes)

A list is the most versatile data type in all functional programming languages. Later in the book, the reader will be introduced to arrays, vectors, matrices and tensors. A list is simply a tool for storing data. In this tutorial, readers will be shown how to define lists and how to access the elements in a list.

| Python Command Lines | Comments |
|---|---|
| `>>> a = [1, 2, 3, 4, 5]` | `# A simple list.` |
| `>>> type(a)` | `# a is a class list.` |
| `>>> a[0]` | `# 1st element, zero-based indexing.` |
| `>>> a[-1]` | `# The last element.` |
| `>>> len(a)` | `# The number of elements.` |
| `>>> min(a)` | `# The smallest element.` |
| `>>> max(a)` | `# The largest element.` |
| `>>> 5 in a` | `# True, 5 is in a.` |
| `>>> 2 * a` | `# [1,2,3,4,5,1,2,3,4,5].` |
| `>>> a.append(6)` | `# Now a=[1, 2, 3, 4, 5, 6]` |
| `>>> a.remove(6)` | `# Removes the first 6.` |
| `>>> print(a)` | `# a=[1, 2, 3, 4, 5].` |
| `>>> a[1 : 3]` | `# Slice to get [2, 3].` |
| `>>> list(range(5))` | `# [0, 1, 2, 3, 4].` |
| `>>> list(range(4 , 9))` | `# [4, 5, 6, 7, 8].` |
| `>>> list(range(2, 10, 2))` | `# [2, 4, 6, 8].` |
| `>>> list(range(10, 5, -2))` | `# [10, 8, 6].` |
| `>>> A = [[1, 2], [3, 4]]` | `# A list of lists.` |
| `>>> A[0][1]` | `# Second element in list one.` |
| `>>> names = ["Jon", "Seb", "Liz"]` | `# A list of names.` |
| `>>> names.index("Seb")` | `# Returns 1.` |
| `>>> names.pop(1)` | `# Returns 'Seb' and removes from names.` |
| `>>> quit()` | `# Quits Python IDLE.` |

Note that Python uses zero-based indexing so that the first item has index zero, and the command range(n) starts with zero and lists the integers up to but not including n.