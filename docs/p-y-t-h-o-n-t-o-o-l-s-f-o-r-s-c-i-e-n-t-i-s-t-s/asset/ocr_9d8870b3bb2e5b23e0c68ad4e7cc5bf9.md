When used with strings, the + addition operator becomes the string concatenation operator. Also note that spaces are legitimate characters, so I added a space before the single quote at the end of 'Hello.' Alternatively, as the space could have been added before world, or separated out entirely, as shown here:

```
```
In [70]: 'Hello,' + ' ' + 'world!'
Out[70]: 'Hello, world!'
```
```

Likewise, the * multiplication operator becomes the string replication operator when a string is multiplied by an integer:

```
```
In [71]: 'Ha' * 7
Out[71]: 'HaHaHaHaHaHaHa'
```
```

This can be useful for drawing in scripts, such as generating a dividing line within your code:

```
```
In [72]: '-' * 20
Out[72]: '--------------------'
```
```

Of course, you can't mix and match these easily among data types. You can't add a number to a string, for instance, or multiply two words together.

# # String Formatting

In many cases, you'll want to create a string that includes other strings. For example, you might want to reference a variable in the print() function. Format strings, also called f-strings, make this easy. You just need to prefix the string with an f and put the variable name in curly brackets, as follows:

```
```
In [73]: solute = 'salt'

In [74]: solvent = 'water'

In [75]: print(f'{solute} dissolves in {solvent}')
salt dissolves in water
```
```

**NOTE** If you're working in the console, you can omit the print() function and apply the f-string directly (such as: f'{solute} dissolves in {solvent}').

Within an f-string, expressions in curly brackets are evaluated at runtime:

```
```
In [76]: print(f'The circumference of a 10-inch circle is {10 * 3.14159}')
The circumference of a 10-inch circle is 31.4159
```
```