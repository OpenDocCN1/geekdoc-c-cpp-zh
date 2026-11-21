length, it is frequently desired to then remove those extra blank spaces to use the string in its original form.

```
>> names = char('Sue', 'Cathy', 'Xavier')
names =
Sue
Cathy
Xavier
>> namel = names(1,:)
namel =
Sue
>> length(namel)
ans =
  6
>> namel = deblank(namel);
>> length(namel)
ans =
  3
```

> **Note**
> The **deblank** function
> only removes trailing
> blanks from a string, not
> leading blanks.

The **strtrim** function will remove both leading and trailing blanks from a string,
but not blanks in the middle of the string. In the following example, the three
blanks in the beginning and four blanks in the end are removed, but not the
two blanks in the middle. Highlighting the result in the Command Window
with the mouse would show the blank spaces.

```
>> strvar = [blanks(3) 'xx' blanks(2) 'yy' blanks(4)]
strvar =
  xx  yy
>> length(strvar)
ans =
  13
>> strtrim(strvar)
ans =
xx  yy
>> length(ans)
ans =
  6
```

# ## 7.2.4 Changing case

MATLAB has two functions that convert strings to all uppercase letters, or all
lowercase, called **upper** and **lower**.

```
>> mystring = 'AbCDEfgh';
>> lower(mystring)
ans =
abcdefgh
```