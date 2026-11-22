# TEST YOUR KNOWLEDGE

10. If x = '30_000_000', what data type is x?

11. Which of the following is the result of running the code f'{3.14159:.2f}' in Jupyter Qt console?
a. '.3.14'
b. '3.14,159'
c. '3.14159e+00'
d. '314.15%2'

12. Draw an owl in the text editor and print it to the screen. Each line of code should not exceed 79 characters.

13. Write a program that converts 1,824 seconds into minutes and seconds and then print the results.

# String Slicing

Each character in a string has a unique index that locates it within the string. Think of this as the character's address. Python starts counting with 0; thus, the index for the first character in a string is 0, not 1.

In the console, enter the following to retrieve the first and last characters in the string 'PYTHON':

```
In [86]: x = 'PYTHON'
```

```
In [87]: x[0]
Out[87]: 'P'
```

```
In [88]: x[5]
Out[88]: 'N'
```

To use an index, enter the variable name (such as x) with the index that you want in square brackets ([]). Note that, even though PYTHON has six characters, the last index is 5, again because Python starts counting at 0.

If you ask for an index beyond the end of the string, you will get the (very common) index out of range error:

```
In [89]: x[6]
Traceback (most recent call last):
File "<ipython-input-89-04aa5bc9ece>", line 1, in <module>
x[6]
IndexError: string index out of range
```