This will also print the elements of the nested list in order: 1, 2, 3, 4, 5, 6, 7, 8, 9

# ## 5.2.2.3 Negative Indexing

In Python, negative indexing is a way to access elements of a data structure, such as a list or string, by specifying a negative numerical position or index. The last element in a data structure has an index of -1, the second to last element has an index of -2, and so on.

# ### Positive Indexing

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| H | E | L | L | O | W | O | R | L | D |
| -11 | -10 | -9 | -8 | -7 | -6 | -5 | -4 | -3 | -2 |

# ### Negative Indexing

For example, to access the last element in “mylist”, you would use the code:

```
mylist[-1]
```

Here is an example of using negative indexing to access the last element of a list:

# ### Code 5.11: To access element from a list using negative indexing.

```
mylist = [1, 2, 3, 4, 5]
print(mylist[-1]) # Output: 5
```

# ### Code 5.12: To access the second to last element of a string:

```
mystring = "hello"
print(mystring[-2]) # Output: "l"
```

You can also use negative indexing with slicing to access a range of elements in a data structure. For example, to get a sub-list of the second to last 3 elements in “mylist”, you would use the code 5.13:

```
mylist[-3:-1] # Output: [3,4]
```

Negative indexing is useful when you want to access elements from the end of a data structure without knowing the exact size of the data structure. It can also make your code more readable by eliminating the need to subtract the size of the data structure from the index to find the corresponding element.