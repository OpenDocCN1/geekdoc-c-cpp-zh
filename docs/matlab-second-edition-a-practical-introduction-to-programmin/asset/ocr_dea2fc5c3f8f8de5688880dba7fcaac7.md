When used in an if statement, it is not necessary to test the value to see whether the result from **isletter** is equal to 1 or 0; this is redundant. In other words, in the condition of the **if** statement,

```
isletter(mychar)
```

and

```
isletter(mychar) == 1
```

would produce the same results.

# QUICK QUESTION!

How can we write our own function myisletter to accomplish the same result as isletter? Answer: The function would compare the character's position within the character encoding.

```
myisletter.m
function outlog = myisletter(inchar)
% myisletter returns true if the input argument
% is a letter of the alphabet or false if not
% Format of call: myisletter(inputCharacter)
% Returns logical 1 or 0
if inchar >= 'a' && inchar <= 'z' ...
    || inchar >= 'A' && inchar <= 'Z'
    outlog = logical(1);
else
    outlog = logical(0);
end
end
```

Remember that it is necessary to check for both lowercase and uppercase letters. Also, the function must return logical 1 or 0.

The function isempty returns logical true if a variable is empty, logical false if it has a value, or an error message if the variable does not exist. Therefore, it can be used to determine whether a variable has a value yet or not. For example,

```
>> clear
>> isempty(evec)
??? Undefined function or variable 'evec'.
```