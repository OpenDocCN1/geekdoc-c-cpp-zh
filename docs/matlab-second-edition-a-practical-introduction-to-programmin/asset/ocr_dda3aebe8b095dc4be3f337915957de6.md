Examples of running this script when the user enters invalid and then valid radii are shown as follows:

```
>> checkradius
Please enter the radius: -4
Sorry: -4.00 is not a valid radius

>> checkradius
Please enter the radius: 5.5
For a circle with a radius of 5.50, the area is 95.03
```

The `if-else` statement in this example chooses between two actions: printing an error message, or using the radius to calculate the area and then printing out the result. Note that the action of the `if` clause is a single statement, whereas the action of the `else` clause is a group of three statements.

# 3.4 NESTED IF-ELSE STATEMENTS

The `if-else` statement is used to choose between two actions. To choose from more than two actions the `if-else` statements can be *nested*, meaning one statement inside of another. For example, consider implementing the following continuous mathematical function y = f(x):

```
y = 1   if x < -1
y = x^2 if -1 <= x <= 2
y = 4   if x > 2
```

The value of y is based on the value of x, which could be in one of three possible ranges. Choosing which range could be accomplished with three separate if statements, as follows:

```
if x < -1
    y = 1;
end
if x >= -1 && x <= 2
    y = x^2;
end
if x > 2
    y = 4;
end
```

Since the three possibilities are mutually exclusive, the value of y can be determined by using three separate if statements. However, this is not very efficient code: all three logical expressions must be evaluated, regardless of the range in which x falls. For example, if x is less than -1, the first expression is true and 1 would be assigned to y. However, the two expressions in the next two if statements are still evaluated. Instead of writing it in the preceding