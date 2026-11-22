# Printing Tuples

Running print() on a tuple can be frustrating, as the default display includes the commas and quotation marks:

```
In [55]: names = 'Harry', 'Ron', 'Hermione'
```

```
In [56]: print(names)
('Harry', 'Ron', 'Hermione')
```

To fix this, you can use the join() string method to print only the strings in a tuple:

```
In [57]: print(' '.join(names))
Harry Ron Hermione
```

In this example, we joined each item in the tuple using a space ( ' '). You can use other characters to join items, such as the newline escape sequence (\n):

```
In [58]: print('\n'.join(names))
Harry
Ron
Hermione
```

The join() method works only for sequences composed of strings. To handle mixed data types, include the map() built-in function:

```
In [59]: tup = 'Steve', 5, 'a', 5
```

```
In [60]: print(' '.join(map(str, tup)))
Steve 5 a 5
```

You can also use the splat operator (*) to print a tuple efficiently and attractively:

```
In [61]: print(*tup, sep='\n')
Steve
5
a
5
```

Splat takes the tuple as input and expands it into positional arguments in the function call. The last argument is the separator used between items for printing. The default separator is a space (sep=' ').