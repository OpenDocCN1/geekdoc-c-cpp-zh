Note that the variable name must always be on the left, and the expression on the right. An error will occur if these are reversed.

```
>> 6 = mynum
  6 =
mynum
```

```
Error: The expression to the left of the equals sign is not
a valid target for an assignment.
>>
```

Putting a semicolon at the end of a statement suppresses the output. For example,

```
>> res = 9 - 2;
>>
```

This would assign the result of the expression on the right side, the value 7, to the variable res; it just does not show that result. Instead, another prompt appears immediately. However, at this point in the Workspace Window both the variables mynum and res and their values can be seen.

The spaces in a statement or expression do not affect the result, but make it easier to read. The following statement, which has no spaces, would accomplish exactly the same result as the previous statement:

```
>> res = 9 - 2;
```

MATLAB uses a default variable named ans if an expression is typed at the prompt and it is not assigned to a variable. For example, the result of the expression 6 + 3 is stored in the variable ans:

```
>> 6 + 3
ans =
   9
```

This default variable is reused any time only an expression is typed at the prompt.

A shortcut for retyping commands is to hit the up arrow ↑, which will go back to the previously typed command(s). For example, if you decided to assign the result of the expression 6 + 3 to a variable named result instead of using the default variable ans, you could hit the up arrow and then the left arrow to modify the command rather than retyping the entire statement:

```
>> result = 6 + 3
result =
   9
```

This is very useful, especially if a long expression is entered and it contains an error, and it is desired to go back to correct it.

> **Note**
> In the remainder of the text, the prompt that appears after the result will not be shown.