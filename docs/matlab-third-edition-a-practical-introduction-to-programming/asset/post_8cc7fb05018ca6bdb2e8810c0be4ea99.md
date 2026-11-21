
function is the heading (an instruction), and the rest are labels that appear on the pushbuttons. The function returns the number of the button that is pushed. For example.

```
>> mypick = menu('Pick a pizza','Cheese','Shroom','Sausage');
```

will display the Figure Window seen in Figure 4.1 and store the result of the user’s button push in the variable mypick.

There are three buttons, the equivalent values of which are 1, 2, and 3. For example: if the user pushes the “Sausage” button, mypick would have the value 3:

```
>> mypick
mypick =
3
```

Note that the strings ‘Cheese’, ‘Shroom’, and ‘Sausage’ are just labels on the buttons. The actual value of the button push in this example would be 1, 2, or 3, so that is what would be stored in the variable mypick.

A script that uses this menu function would then use either an if-else statement or a switch statement to take an appropriate action based on the button pushed. For example, the following script simply prints which pizza to order, using a switch statement.

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_128_0.png)

```
pickpizza.m
%This script asks the user for a type of pizza
% and prints which type to order using a switch
mypick = menu('Pick a pizza','Cheese','Shroom','Sausage');
switch mypick
    case 1
        disp('Order a cheese pizza')
    case 2
        disp('Order a mushroom pizza')
    case 3
        disp('Order a sausage pizza')
    otherwise
        disp('No pizza for us today')
end
```

This is an example of running this script and clicking on the “Sausage” button:

```
>> pickpizza
Order a sausage pizza
```

## QUICK QUESTION!

How could the otherwise action get executed in this switch statement?

Answer If the user clicks on the red "X" on the top of the menu box to close it instead of on one of the three buttons, the value returned from the menu function will be 0, which will cause the otherwise clause to be executed. This could also have been accomplished using a case 0 label instead of otherwise

Instead of using a switch statement in this script, an alternative method would be to use an if-else statement with elseif clauses.

```
%This script asks the user for a type of pizza
% and prints which type to order using if-else
mypick = menu('Pick a pizza','Cheese','Shroom','Sausage');
if mypick == 1
    disp('Order a cheese pizza')
elseif mypick == 2
    disp('Order a mushroom pizza')
elseif mypick == 3
    disp('Order a sausage pizza')
else
    disp('No pizza for us today')
end
```

## PRACTICE 4.5

Write a function that will receive one number as an input argument. It will use the menu function to display Choose a function and will have buttons labeled 'fix', 'floor', and 'abs'. Using a switch statement, the function will then calculate and return the requested function (e.g. if 'abs' is chosen, the function will return the absolute value of the input argument). Choose a fourth function to return if the user clicks on the red 'X' instead of pushing a button.

## 4.6 THE "IS" FUNCTIONS IN MATLAB

There are a lot of functions that are built into MATLAB that test whether or not something is true; these functions have names that begin with the word "is". For example, we have already seen the use of the isequal function to compare arrays for equality. As another example, the function called isletter returns logical 1 if the character argument is a letter of the alphabet or 0 if it is not:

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

## QUICK QUESTION!

How can we write our own function myisletter to accomplish the same result as isletter?

### Answer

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

## PRACTICE 4.6

Prompt the user for a string and then print either the string that the user entered or an error message if the user did not enter anything.

The function isempty returns logical true if a variable is empty, logical false if it has a value, or an error message if the variable does not exist. Therefore, it can be used to determine whether a variable has a value yet or not. For example,

```
>> clear
>> isempty(evec)
Undefined function or variable 'evec'.

>> evec = [ ];
>> isempty(evec)
ans =
 1

>> evec = [evec 5];
>> isempty(evec)
ans =
 0
```

The isempty function will also determine whether or not a string variable is empty. For example, this can be used to determine whether the user entered a string in an input function:

```
>> istr = input('Please enter a string: ','s');
Please enter a string:
>> isempty(istr)
ans =
 1
```

The function iskeyword will determine whether or not a string is the name of a keyword in MATLAB, and therefore something that cannot be used as an identifier name. By itself (with no arguments), it will return the list of all keywords. Note that the names of functions like 'sin' are not keywords, so their values can be overwritten if used as an identifier name.

```
>> iskeyword('sin')
ans =
 0
```

```
>> iskeyword('switch')
ans =
 1
```

```
>> iskeyword
ans =
 'break'
 'case'
 'catch'
 % etc.
```

There are many other “is” functions; the complete list can be found in the Help browser.

## Explore Other Interesting Features

- There are many other “is” functions. As more concepts are covered in the book, more and more of these functions will be introduced. Others you may want to explore now include `isvarname`, and functions that will tell you whether an argument is a particular type or not (`ischar`, `isfloat`, `isinteger`, `logical`, `isstr`, `isreal`).
- There are “is” functions to determine the type of an array: `ivector`, `isrow`, `iscolumn`.
- The `try/catch` functions are a particular type of if-else used to find and avoid potential errors. They may be a bit complicated to understand at this point, but keep them in mind for the future!

## Summary

- **Common Pitfalls**
  - Using = instead of == for equality in conditions.
  - Putting a space in the keyword elseif.
  - Not using quotes when comparing a string variable to a string, such as
    ```
    letter == y
    ```
    instead of
    ```
    letter == 'y'
    ```
  - Not spelling out an entire logical expression. An example is typing
    ```
    radius || height == 0
    ```
    instead of
    ```
    radius == 0 || height == 0
    ```
    or typing
    ```
    letter == 'y' || 'Y'
    ```
    instead of
    ```
    letter == 'y' || letter == 'Y'
    ```
  - Note that these are logically incorrect, but would not result in error messages. Note also that the expression “`letter == 'y' || 'Y'`” will *always* be true, regardless of the value of the variable `letter`, as ‘`Y`’ is a nonzero value and therefore a true expression.
  - Writing conditions that are more complicated than necessary, such as

```
if (x < 5) == 1
instead of just
if (x < 5)
```

(The "==1" is redundant.)

  - Using an if statement instead of an if-else statement for error-checking; for example,

```
if error occurs
 print error message
end
continue rest of code
instead of
if error occurs
 print error message
else
 continue rest of code
end
```

In the first example, the error message would be printed but then the program would continue anyway.

## Programming Style Guidelines

- Use indentation to show the structure of a script or function. In particular, the actions in an if statement should be indented.

- When the else clause isn't needed, use an if statement rather than an if-else statement. The following is an example:

```
if unit == 'i'
 len = len * 2.54;
else
 len = len; % this does nothing so skip it!
end
```

Instead, just use:

```
if unit == 'i'
 len = len * 2.54;
end
```

- Do not put unnecessary conditions on else or elseif clauses. For example, the following prints one thing if the value of a variable number is equal to 5, and something else if it is not.

```
if number == 5
 disp('It is a 5')
else(number == 5)
 disp('It is not a 5')
end
```
