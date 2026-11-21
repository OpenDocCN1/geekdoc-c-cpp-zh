MATLAB gave an **error message** and repeated the prompt. However, if t is the name of a variable, MATLAB will take its value as the input.

```
```matlab
>> t = 11;
>> num = input('Enter a number: ')
Enter a number: t
num =
 11
```
```

Separate input statements are necessary if more than one input is desired. For example,

```
```matlab
>> x = input('Enter the x coordinate: ');
>> y = input('Enter the y coordinate: ');
```
```

Normally in a script the results from **input** statements are suppressed with a semicolon at the end of the assignment statements.

# PRACTICE 3.2

Create a script that would prompt the user for a length, and then use 'f' for feet or 'm' for meters, and store both inputs in variables. For example, when executed it would look like this (assuming the user enters 12.3 and then m):

```
```
Enter the length: 12.3
Is that f(eet)or m(eters)? m
```
```

# 3.3.2 Output Statements: disp and fprintf

Output statements display strings and/or the results of expressions, and can allow for **formatting**, or customizing how they are displayed. The simplest output function in MATLAB is **disp**, which is used to display the result of an expression or a string without assigning any value to the default variable **ans**. However, **disp** does not allow formatting. For example,

```
```matlab
>> disp('Hello')
Hello
>> disp(4^3)
64
```
```

Formatted output can be printed to the screen using the **fprintf** function. For example,

```
```matlab
>> fprintf('The value is %d, for sure!\n',4^3)
The value is 64, for sure!
>>
```
```