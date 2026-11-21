# QUICK QUESTION!

What would be the result if the user enters blank spaces after other characters? For example, the user here entered "xyz " (four blank spaces):

```
```matlab
>> mychar = input('Enter chars: ', 's')
Enter chars: xyz
mychar =
xyz
```
```

```
```matlab
>> length(mychar)
ans =
   7
```
```

The length can be seen in the Command Window by using the mouse to highlight the value of the variable; the xyz and four spaces will be highlighted.

# Answer

The space characters would be stored in the string variable. It is difficult to see above, but is clear from the length of the string.

It is also possible for the user to type quotation marks around the string rather than including the second argument 's' in the call to the input function.

```
```matlab
>> name = input('Enter your name: ')
Enter your name: 'Stormy'
name =
Stormy
```
```

However, this assumes that the user would know to do this so it is better to specify that character input is desired in the input function itself. Also, if the 's' is specified and the user enters quotation marks, these would become part of the string.

```
```matlab
>> name = input('Enter your name: ', 's')
Enter your name: 'Stormy'
name =
'Stormy'
>> length(name)
ans =
   8
```
```

Note what happens if string input has not been specified, but the user enters a letter rather than a number.

```
```matlab
>> num = input('Enter a number: ')
Enter a number: t
Error using input
Undefined function or variable 't'.

Enter a number: 3
num =
   3
```
```