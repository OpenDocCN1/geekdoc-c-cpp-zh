![](bbox=[0.22, 0.05, 0.58, 0.36])

FIGURE 4-10 Looping through a dictionary with .items() and two variable names.

# # Data Dictionary Methods

If you've been diligently following along chapter to chapter, you may have noticed that some of the methods for data dictionaries look similar to those for lists, tuples, and sets. So maybe now would be a good time to list all the methods that dictionaries offer for future reference. (See Table 4-1.) You've already seen some put to use in this chapter. We get to the others a little later.

# TABLE 4-1 Data Dictionary Methods

| Method | What it Does |
| :--- | :--- |
| clear() | Empties the dictionary by removing all keys and values. |
| copy() | Returns a copy of the dictionary. |
| fromkeys() | Returns a new copy of the dictionary but with only specified keys and values. |
| get() | Returns the value of the specified key, or None if it doesn't exist. |
| items() | Returns a list of items as a tuple for each key-value pair. |
| keys() | Returns a list of all the keys in a dictionary. |
| pop() | Removes the item specified by the key from the dictionary, and stores it in a variable. |
| popitem() | Removes the last key-value pair. |