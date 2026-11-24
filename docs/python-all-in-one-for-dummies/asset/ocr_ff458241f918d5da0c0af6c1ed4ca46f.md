| Method | What It Does |
| :--- | :--- |
| clear() | Empties the dictionary by removing all keys and values. |
| copy() | Returns a copy of the dictionary. |
| fromkeys() | Returns a new copy of the dictionary but with only specified keys and values. |
| get() | Returns the value of the specified key, or None if it doesn’t exist. |
| items() | Returns a list of items as a tuple for each key:value pair. |
| keys() | Returns a list of all the keys in a dictionary. |
| pop() | Removes the item specified by the key from the dictionary, and returns its value. |
| popitem() | Removes the last key:value pair. |
| setdefault() | Returns the value of the specified key. If the key doesn’t exist, inserts the key with the specified value and returns it. |
| update() | Updates the value of an existing key, or adds a new key:value pair if the specified key isn’t already in the dictionary. |
| values() | Returns a list of all the values in the dictionary. |

# # Copying a Dictionary

If you need to make a copy of a dictionary to work with, use this syntax:

```
newdictionaryname = dictionaryname.copy()
```

Replace newdictionaryname with whatever you want to name the new dictionary. Replace dictionaryname with the name of the existing dictionary that you want to copy.

Figure 4-11 shows a simple example in which we created a dictionary named people, and then created a dictionary named peeps2 as a copy of the people dictionary. Printing the contents of each dictionary shows that they’re identical.