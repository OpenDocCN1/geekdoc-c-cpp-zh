instead of

```
```
if error occurs
    print error message
else
    continue rest of code
end
```
```

In the first example, the error message would be printed but then the program would continue anyway.

# Programming Style Guidelines

+   - Use indentation to show the structure of a script or function. In particular, the actions in an `if` statement should be indented.

+   - When the `else` clause is not needed, use an `if` statement rather than an `if-else` statement. The following is not an example:

```
```
if unit == 'i'
    len = len * 2.54;
else
    len = len; % this does nothing so skip it!
end
```
```

Instead, just use:

```
```
if unit == 'i'
    len = len * 2.54;
end
```
```

+   - Do not put unnecessary conditions on `else` or `elseif` clauses. For example, the following prints one thing if the value of a variable “number” is equal to 5, and something else if it is not.

```
```
if number == 5
    disp('It is a 5')
elseif number ~= 5
    disp('It is not a 5')
end
```
```

The second condition, however, is not necessary. Either the value is 5 or not, so just the `else` would handle this:

```
```
if number == 5
    disp('It is a 5')
else
    disp('It is not a 5')
end
```
```

+   - When using the `menu` function, ensure that the program handles the situation when the user clicks on the red ‘X’ on the menu box rather than pushing one of the buttons.