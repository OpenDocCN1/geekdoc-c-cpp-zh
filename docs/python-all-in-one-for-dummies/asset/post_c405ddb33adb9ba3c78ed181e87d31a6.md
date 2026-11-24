
Lastly, you can loop through the keys and values at the same time by using `.items()` after the dictionary name in the `for` loop. But you will need two variables after the `for` as well, one to reference the key and the other to reference the value. If you want the code to display both variables as it's looping through the dictionary, you'll need to use those names inside the parentheses of the `print`.

For example, the loop in Figure 4-10 uses two variable names, `key` and `value` (although they could be x and y or anything else) to loop through `people.items()`. The `print` statement displays both the key and the value with each pass through the loop. The `print()` also has an equal sign (enclosed in quotation marks) to separate the key from the value. As you can see in the output, you get a list of all the keys followed by an equal sign and the value assigned to that key.

```
# Make a data dictionary named people
people = {
    'htanaka': 'Haruka Tanaka',
    'ppatel': 'Priya Patel',
    'bgarcia': 'Benjamin Alberto Garcia',
    'zmin': 'Zhang Min',
    'afarooqi': 'Ayesha Farooqi',
    'hjackson': 'Henry Jackson'
}

# Loop through items to get the key and the value.
for key, value in people.items():
    # Show the key and value with = in between.
    print(key, '=', value)
```

Haruka = Haruka Tanaka
Priya = Priya Patel
benjamin = Benjamin Alberto Garcia
zmin = Zhang Min
ayesha = Ayesha Farooqi
hjackson = Henry Jackson
patel = Priya Patel
hgarcia = Benjamin Alberto Garcia
afarooqi = Ayesha Farooqi
hjackson = Henry Jackson

## Dictionary Methods

If you've been diligently following along chapter to chapter, you may have noticed that some of the methods for data dictionaries look similar to those for lists, tuples, and sets. So maybe now would be a good time to list, in Table 4-1, all the methods that dictionaries offer. You've already seen some put to use in this chapter. We get to the others a little later.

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

### Copying a Dictionary

If you need to make a copy of a dictionary to work with, use this syntax:

```
newdictionaryname = dictionaryname.copy()
```

Replace newdictionaryname with whatever you want to name the new dictionary. Replace dictionaryname with the name of the existing dictionary that you want to copy.

Figure 4-11 shows a simple example in which we created a dictionary named people, and then created a dictionary named peeps2 as a copy of the people dictionary. Printing the contents of each dictionary shows that they’re identical.

```
# Define a dictionary named people.
people = {
    "htanaka": "Haru Tanaka",
    "zmin": "Zhang Min",
    "afarooqi": "Ayesha Farooqi"
}
# Make a copy of the people dictionary and put it in peeps2.
peeps2 = people.copy()
# Show what's in both dictionaries.
print(people)
print(peeps2)
```

{'htanaka': 'Haru Tanaka', 'zmin': 'Zhang Min', 'afarooqi': 'Ayesha Farooqi'}
{'htanaka': 'Haru Tanaka', 'zmin': 'Zhang Min', 'afarooqi': 'Ayesha Farooqi'}

FIGURE 4-11: Copying a dictionary.

## Deleting Dictionary Items

You can remove data from data dictionaries in several ways. The del keyword (short for delete) can remove any item based on its key. The syntax is as follows:

```
del dictionaryname[key]
```

For example, the following code creates a dictionary named people. Then it uses del people["zmin"] to remove the item that has zmin as its key:

```
# Define a dictionary named people.
people = {
    "htanaka": "Haru Tanaka",
    "zmin": "Zhang Min",
    "afarooqi": "Ayesha Farooqi"
}
# Show original people dictionary.
print(people)
# Remove zmin from the dictionary.
del people["zmin"]
# Show what's in people now.
print(people)
```

Printing the contents of the dictionary shows that zmin is no longer in that dictionary:

```
{'htanaka': 'Haru Tanaka', 'zmin': 'Zhang Min', 'afarooqi': 'Ayesha Farooqi'}
{'htanaka': 'Haru Tanaka', 'afarooqi': 'Ayesha Farooqi'}
```

If you forget to include a specific key with the del keyword and specify only the dictionary name, the entire dictionary is deleted, even its name. For example, suppose you executed del people instead of using del people["zmin"] in the preceding code. The output of the second print(people) would be an error, as in the following, because after the people dictionary is deleted it no longer exists and its content can't be displayed:

```
{'tanaka': 'Haru Tanaka', 'zmin': 'Zhang Min', 'afarooqi': 'Ayesha Farooqi'}
----------------------------------------
NameError Traceback (most recent call last)
<ipython-input-32-24d01f5e8cf0> in <module>()
     13
---> 14 print(people)
     15 print(people)
NameError: name 'people' is not defined
```

To remove all key:value pairs from a dictionary without deleting the entire dictionary, use the clear method with this syntax:

```
dictionaryname.clear()
```

The following code creates a dictionary named people, puts some key:value pairs in it, and then prints the dictionary so that you can see its content. Then, people.clear() empties all the data:

```
# Define a dictionary named people.
people = {
    'tanaka': 'Haru Tanaka',
    'zmin': 'Zhang Min',
    'afarooqi': 'Ayesha Farooqi',
}
# Show original people dictionary.
print(people)
# Remove all data from the dictionary.
people.clear()
# Show what's in people now.
print(people)
```

The output of running this code shows that the people dictionary initially contains three property:value pairs. After using people.clear() to wipe the people dictionary clear, printing it displays {}, which is Python's way of telling you that the dictionary is empty.

```
{'tanaka': 'Haru Tanaka', 'zmin': 'Zhang Min', 'afarooqi': 'Ayesha Farooqi'}
{}
```

The pop() method offers another way to remove data from a dictionary. The pop() method actually does two things:

- If you store the results of the pop() method in a variable, that variable gets the value of the popped key.
- Regardless of whether you store the result of the pop() method in a variable, the specified key is removed from the dictionary.

Figure 4-12 shows an example that first displays the entire dictionary in the output. Then adios = people.pop("zmin") is executed, putting the value of the zmin key in a variable named adios. We then print the adios variable so that we can see that it contains Zhang Min, the value of the zmin key. Printing the entire people dictionary again proves that zmin has been removed from the dictionary.

```
# Define a dictionary named people.
people = {
    'htanaka': 'Haru Tanaka',
    'zmin': 'Zhang Min',
    'afarooqi': 'Ayesha Farooqi'
}
# Show original people dictionary.
print(people)
# Pop zmin from the dictionary, store its value in adios variable.
adios = people.pop("zmin")
# Print the contents of adios and people.
print(adios)
print(people)
```

```
{'htanaka': 'Haru Tanaka', 'zmin': 'Zhang Min', 'afarooqi': 'Ayesha Farooqi'}
Zhang Min
{'htanaka': 'Haru Tanaka', 'afarooqi': 'Ayesha Farooqi'}
```

FIGURE 4-12: Popping an item from a dictionary.

Data dictionaries offer a variation on pop() that uses this syntax:

```
dictionaryname.popitem()
```

This syntax is tricky because in some earlier versions of Python, it would remove an item at random. That's weird unless you're writing a game or something and want to remove things at random. But as of Python version 3.7 (the version used in this book), popitem() always removes the last key:value pair.

If you store the results of the popitem() in a variable, you don't get that item's value, which is different from the way pop() works. Instead, you get both the key and its value. The dictionary no longer contains that key:value pair. So, in other words, if you replace adios = people.pop("zmin") in Figure 4-12 with adios = people.popitem(), the output will be as follows:

```
{'htanaka': 'Haru Tanaka', 'zmin': 'Zhang Min', 'afarooqi': 'Ayesha Farooqi'}
('afarooqi', 'Ayesha Farooqi')
{'htanaka': 'Haru Tanaka', 'zmin': 'Zhang Min'}
```
