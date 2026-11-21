```
>> isletter('h')
ans =
1
>> isletter('4')
ans =
0
```

The isletter function will return logical true or false so it can be used in a condition in an if statement. For example, here is code that would prompt the user for a character, and then print whether or not it is a letter:

```
mychar = input('Please enter a char: ','s');
if isletter(mychar)
    disp('Is a letter')
else
    disp('Not a letter')
end
```

When used in an if statement, it is not necessary to test the value to see whether the result from isletter is equal to 1 or 0; this is redundant. In other words, in the condition of the if statement,

```
isletter(mychar)
```

and

```
isletter(mychar) == 1
```

will produce the same results.

# QUICK QUESTION!

How can we write our own function myisletter to accomplish the same result as isletter?

# Answer

The function would compare the character's position within the character encoding.

```
myisletter.m
% function outlog = myisletter(inchar)
% myisletter returns true if the input argument
% is a letter of the alphabet or false if not
% Format of call: myisletter(inputCharacter)
% Returns logical 1 or 0

outlog = inchar >= 'a' && inchar <= 'z' ...
    || inchar >= 'A' && inchar <= 'Z';
end
```

Note that it is necessary to check for both lowercase and uppercase letters.