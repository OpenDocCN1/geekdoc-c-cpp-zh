| Method | What it Does |
| :--- | :--- |
| setdefault() | Returns the value of the specified key. If the key does not exist: Insert the key, with the specified value. |
| update() | Updates the value of an existing key, or adds a new key-value pair if the specified key isn't already in the dictionary. |
| values() | Returns a list of all the values in the dictionary. |

# # Copying a Dictionary

If you need to make a copy of a data dictionary to work with, use this syntax:

```
```
newdictionaryname = dictionaryname.copy()
```
```

Replace newdictionaryname with whatever you want to name the new dictionary. Replace dictionaryname with the name of the existing dictionary that you want to copy.

Figure 4-11 shows a simple example in which we created a dictionary named people. Then we create another dictionary named peeps2 as a copy of that people dictionary. Printing the contents of each dictionary shows that they are indeed identical.

![](bbox=[0.24, 0.565, 0.78, 0.77])

FIGURE 4-11: Copying a dictionary.

# # Deleting Dictionary Items

There are several ways to remove data from data dictionaries. The del keyword (short for delete) can remove any item based on its key. The syntax is as follows: