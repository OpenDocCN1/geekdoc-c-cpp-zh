```
y = 1  if x < -1
y = x^2  if -1 <= x <= 2
y = 4  if x > 2
```

The value of y is based on the value of x, which could be in one of three possible ranges. Choosing which range could be accomplished with three separate if statements, as follows:

```
if x < -1
    y = -1;
end
if x >= -1 && x <=2
    y = x^2;
end
if x > 2
    y = 4;
end
```

Note that the && in the expression of the second if statement is necessary. Writing the expression as -1<=x<=2 would be incorrect; recall from Chapter 1 that that expression would always be true, regardless of the value of the variable x.

As the three possibilities are mutually exclusive, the value of y can be determined by using three separate if statements. However, this is not very efficient code: all three logical expressions must be evaluated, regardless of the range in which x falls. For example, if x is less than -1, the first expression is true and 1 would be assigned to y. However, the two expressions in the next two if statements are still evaluated. Instead of writing it this way, the statements can be nested so that the entire if-else statement ends when an expression is found to be true:

```
if x < -1
    y = 1;
else
    % If we are here, x must be >= -1
    % Use an if-else statement to choose
    % between the two remaining ranges
    if x < 2
        y = x^2;
    else
        % No need to check
        % If we are here, x must be > 2
        y = 4;
    end
end
```