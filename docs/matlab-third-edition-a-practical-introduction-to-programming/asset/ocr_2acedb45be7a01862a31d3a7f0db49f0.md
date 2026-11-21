than being assigned in the script. Also, it would be better to have the script print the output in a nice, informative way. Statements that accomplish these tasks are called *input/output* statements, or *I/O* for short. Although, for simplicity, examples of input and output statements will be shown here in the Command Window, these statements will make the most sense in scripts.

# ## 3.3.1 Input Function

Input statements read in values from the default or standard input device. In most systems, the default input device is the keyboard, so the input statement reads in values that have been entered by the *user*, or the person who is running the script. To let the user know what he or she is supposed to enter, the script must first prompt the user for the specified values.

The simplest input function in MATLAB is called *input*. The *input* function is used in an assignment statement. To call it, a string is passed that is the prompt that will appear on the screen, and whatever the user types will be stored in the variable named on the left of the assignment statement. For ease of reading the prompt, it is useful to put a colon and then a space after the prompt. For example,

```
>> rad = input('Enter the radius: ')
Enter the radius: 5
rad =
5
```

If character or string input is desired, 's' must be added as a second argument to the *input* function:

```
>> letter = input('Enter a char: ', 's')
Enter a char: g
letter =
g
```

If the user enters only spaces or tabs before hitting the Enter key, they are ignored and an *empty string* is stored in the variable:

```
>> mychar = input('Enter a character: ', 's')
Enter a character:
mychar =
,,
```

However, if blank spaces are entered before other characters, they are included in the string. In the next example, the user hit the space bar four times before entering 'go'. The *length* function returns the number of characters in the string.

```
>> mystr = input('Enter a string: ', 's')
Enter a string:    go
mystr =
go
>> length(mystr)
ans =
6
```

> **Note**
> Although normally the quotes are not shown around a character or string, in this case they are shown to demonstrate that there is nothing inside of the string.