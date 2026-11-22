Binary files in Spyder's File Explorer include “01” on the file icon. The text file icon uses two straight lines.

Now, let's reopen the shelf and retrieve some data:

```
In [122]: s = shelf.open('dragon_shelf', 'r')
```

```
In [123]: type(s['prefix'])
Out[123]: list
```

```
In [124]: print(f"**Dragon suffixes: {s['suffix']}**")
Dragon suffixes: ['Horntail', 'Fireball', 'Vipertooth']
```

```
In [125]: s.close()
```

After opening the `dragon_shelf` file in read-only mode, you can see that the prefix key refers to a list object. You can also print the suffix list first, despite it being the second list loaded into the shelf. Compare this to the pickle.load() method from the previous section, which returns pickled objects in order.

# Closing Shelves Using the with Statement

Shelving a large volume of data can use a lot of memory, so it's important to close a shelf when you're finished. Because this easily can be overlooked, Python lets you use the with statement when opening shelves so that the files automatically close after some action. Here's an example:

```
In [126]: with shelf.open('dragon_shelf', 'r') as s:
    ...
    print(type(s['prefix']))
...
<class 'list'>
```

Because the with statement closed the shelf after its block executed, subsequent actions on s will raise a ValueError:

```
ValueError: invalid operation on closed shelf
```

# Using Shelf Methods

Shelf objects support most of methods and operations supported by dictionaries (Table 12-10). This is by design and is intended to ease the transition from dictionary-based scripts to those requiring persistent storage.

If you forget the key names in a shelf or if you're using a shelf that you didn't load, you can use the keys() method to retrieve the names. Note that you need to convert the output into a list with the list() function:

```
In [127]: with shelf.open('dragon_shelf', 'r') as s:
    ...
    print(list(s.keys()))
['prefix', 'suffix']
```