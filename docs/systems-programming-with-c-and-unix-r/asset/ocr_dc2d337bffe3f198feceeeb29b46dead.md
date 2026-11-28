```
z=x/y;
disp('Their ratio is ');
disp(z);
```

If this code is stored in a file named `io1.m`, then executing it produces the following output:

```
>> io1
Enter a number: 7
Second number: 3
Their ratio is
2.3333
>>
```

The percent symbol (%) is used to denote a comment. A pair of single quotes (') is used to enclose strings for display in either function.

The input function displays the given text and accepts a numeric value as input. If a nonnumeric value is given, then MATLAB tries to evaluate it as an expression. An expression can contain any defined variables, operators, or functions. For example:

```
>> io1
Enter a number: 3*2+1
Second number: z
Their ratio is
3
>>
```

The first expression is evaluated as 7 and stored in the variable x. The second expression is evaluated as the value from the variable z, which was 2.3333 from the first execution of the program, and is stored in the variable y. The default behavior is to treat all data as mathematical expressions and evaluate them on-the-fly. This shortcut is designed to facilitate mathematical work. This can be contrasted with shell scripting, where the expected work is textual in nature and so the default behavior is to treat all data as strings.

The disp function can display only a single text or variable argument. A more complex output function is fprintf, which is modeled after the C programming function of the same name. For example:

```
>> fprintf('The ratio of %f to %f is %.4f\n',x,y,z);
The ratio of 7.000000 to 2.333300 is 3.0000
>>
```