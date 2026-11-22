Remember, when you open a file using the with statement, it closes automatically.

Entering lines one by one is tedious. The writelines() method lets you write a list of strings into a file, much like the readlines() method offers the ability to read a text file into a list. The following example creates a new haiku as a list, overwrites the existing haiku.txt file, writes the list to the file and then reads the file:

```
In [89]: poem = ['In city fields\n',
   ...:     'Contemplating cherry trees\n',
   ...:     'Strangers are like friends\n']
```

```
In [90]: with open('haiku.txt', 'w') as f:
   ...:     f.writelines(poem)
```

```
In [91]: with open('haiku.txt', 'r') as f:
   ...:     print(f.read())
In city fields
Contemplating cherry trees
Strangers are like friends
```

Oops, we forgot to attribute the haiku to the master Issa. No problem. With the append ('a') file access mode, you can add strings to an existing text file without overwriting the original contents:

```
In [92]: with open('haiku.txt', 'a') as f:
   ...:     f.write('\n--Issa')
```

```
In [93]: with open('haiku.txt', 'r') as f:
   ...:     print(f.read())
In city fields
Contemplating cherry trees
Strangers are like friends
--Issa
```

You can also writelines() to generate new file contents on the fly, as follows:

```
In [94]: with open('a_random_thought.txt', 'w') as f:
   ...:     f.writelines(line for line in poem if line.startswith('C'))
```

```
In [95]: with open('a_random_thought.txt', 'r') as f:
   ...:     print(f.read())
Contemplating cherry trees
```

In this example, we filtered the poem list so that only lines beginning with C were written to the new file.