# # Creating Lists

To create a list, enclose a value or comma-delimited values in square brackets ([]):

```
In [62]: dna_bases = ['adenosine', 'guanine', 'cytosine', 'thymidine']
```

```
In [63]: dna_bases
Out[63]: ['adenosine', 'guanine', 'cytosine', 'thymidine']
```

Because lists are mutable, you can begin with an empty list. For example, you might set up an empty list to hold user input later in the program. Here's how:

```
In [64]: empty_list = []
```

You can also use the built-in list() function to convert other data types, like tuples and strings, into lists:

```
In [65]: my_tuple = 1, 2, 3
```

```
In [66]: my_tuple
Out[66]: (1, 2, 3)
```

```
In [67]: my_list = list(my_tuple)
```

```
In [68]: my_list
Out[68]: [1, 2, 3]
```

> NOTE Because "list" is the name of a function, never use it as a variable name.

# # Working with Lists

Because lists are mutable, you can do a lot more with them than you can with tuples, and they come with more built-in functionality. Table 9-3 summarizes the list methods. You'll need to substitute your own names for those in italics. In addition, you can use the len(), min(), and max() built-in functions from Table 9-2 with lists.

| Method | Description | Example |
|---|---|---|
| append() | Add a single item to the end of a list | `list_name.append(item)` |
| extend() | Add iterable items to the end of a list | `list_name.extend(iterable)` |
| insert() | Insert an item before a given index [i] | `list_name.insert(i, item)` |
| remove() | Remove first item from list with value = item | `list_name.remove(item)` |
| pop() | Remove and return item at given index | `list_name.pop(index)` |
| clear() | Remove all items from a list | `list_name.clear()` |