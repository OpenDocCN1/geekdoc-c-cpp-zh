```
c =
 -1 -4  4
>>
```

The last statement c=a-b is essentially a loop statement. It performs the subtraction on each paired element of a and b to create the c variable. Similar statements can be performed for matrix addition and multiplication. Other mechanisms provide for copying ranges of one matrix to another. Thus, matrix operations provide a convenient shorthand notation for processing tabular data.

The MATLAB language also has the familiar `if` conditional statement. For example:

```
for i=1:3,
    if i == 2,
        disp('Hello');
    end
end
i=0;
while i<3,
    if i >= 2,
        disp('Goodbye');
    else
        disp('Oops - forgot something');
    end
    i=i+1;
end
```

If this code is stored in a file named if1.m, then executing it produces the following output:

```
>> if1
Hello
Hello
Oops - forgot something
Oops - forgot something
Goodbye
>>
```

The if statement tests a condition; if the condition is true, then the statements between the comma following the condition and the end statement are executed. The if statement can be paired with `else` and `elseif` clauses. MATLAB also has a version of the `case` statement that is similar to the C programming case statement.

When working with tabular data, conditional tests are often performed on an entire array. For example, given a sample of test grades, a programmer may want