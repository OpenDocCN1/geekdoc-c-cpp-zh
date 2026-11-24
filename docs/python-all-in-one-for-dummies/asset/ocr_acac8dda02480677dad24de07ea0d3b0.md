# Creating a dictionary from list comprehension

If you have dictionary values and keys in two separate lists, you can zip them together to form a single dictionary, using Python list comprehension syntax and the zip() function. The zip() function pairs up keys and values from the two lists so that everything stays in order. The basic syntax is

```
data_dict = {key: value for key, value in zip(keys_list, values_list)}
```

Replace data_dict with whatever you want to name the new dictionary. Replace keys_list with the name of the list that contains the keys. Replace values_list with the name of the list that contains the values. In the sample code that follows, I named one list “keys” and the other list “values” to simplify the naming:

```
# Simple lists
values = ["First", "Second", "Third", "Fourth", "Fifth"]
keys = [1, 2, 3, 4, 5]

# Use list comprehension to create a dictionary from lists
data_dict = {key: value for (key, value) in zip(keys, values)}
print(data_dict)
```

Running that code displays the final dictionary, as follows:

```
{1: 'First', 2: 'Second', 3: 'Third', 4: 'Fourth', 5: 'Fifth'}
```

So far in this book, we've focused on the most basic core building blocks of Python — the stuff from which all Python apps in the world are created. Going from building blocks to actual “buildings” (apps) requires some more skills and knowledge, which we get to in the next chapter. See you there!