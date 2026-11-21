
## 4.1.1 Representing Logical True and False

It has been stated that conceptually true expressions have the **logical value of 1** and expressions that are conceptually false have the **logical value of 0**. Representing the concepts of **logical true** and **false** in MATLAB is slightly different: the concept of false is represented by the value of 0, but the concept of true can be represented by **_any nonzero value_** (not just 1). This can lead to some strange **logical** expressions. For example:

```
>> all(1:3)
ans =
     1
```

Also, consider the following **if** statement:

```
>> if 5
   disp('Yes, this is true!')
end
Yes, this is true!
```

As 5 is a nonzero value, the condition is **true**. Therefore, when this **logical** expression is evaluated, it will be **true**, so the **disp** function will be executed and "Yes, this is true" is displayed. Of course, this is a pretty bizarre **if** statement — one that hopefully would never be encountered!

However, a simple mistake in an expression can lead to a similar result. For example, let's say that the user is prompted for a choice of 'Y' or 'N' for a yes/no question.

```
letter = input('Choice (Y/N): ', 's');
```

In a script we might want to execute a particular action if the user responded with 'Y'. Most scripts would allow the user to enter either lowercase or uppercase; for example, either 'y' or 'Y' to indicate "yes". The proper expression that would return **true** if the value of _letter_ was 'y' or 'Y' would be

```
letter == 'y' || letter == 'Y'
```

However, if by mistake this was written as:

```
letter == 'y' || 'Y' %Note: incorrect!!
```

this expression would ALWAYS be **true**, regardless of the value of the variable _letter_. This is because 'y' is a nonzero value, so it is a **true** expression. The first part of the expression may be **false**, but as the second expression is **true** the entire expression would be **true**, regardless of the value of the variable _letter_.

## 4.2 THE IF-ELSE STATEMENT

The **if** statement chooses whether or not an action is executed. Choosing between two actions, or choosing from among several actions, is accomplished using **if-else**, nested **if-else**, and **switch** statements.

The if-else statement is used to choose between two statements or sets of statements. The general form is:

```
if condition
    action1
else
    action2
end
```

First, the condition is evaluated. If it is true, then the set of statements designated as “action1” is executed, and that is the end of the if-else statement. If, instead, the condition is false, the second set of statements designated as “action2” is executed, and that is the end of the if-else statement. The first set of statements (“action1”) is called the action of the if clause; it is what will be executed if the expression is true. The second set of statements (“action2”) is called the action of the else clause; it is what will be executed if the expression is false. One of these actions, and only one, will be executed — which one depends on the value of the condition.

For example, to determine and print whether or not a random number in the range from 0 to 1 is less than 0.5, an if-else statement could be used:

```
if rand < 0.5
    disp('It was less than .5!')
else
    disp('It was not less than .5!')
end
```

## PRACTICE 4.2

Write a script printsindegorrrad that:

- will prompt the user for an angle
- will prompt the user for (r)adians or (d)egrees, with radians as the default
- if the user enters 'd', the sind function will be used to get the sine of the angle in degrees; otherwise, the sin function will be used – which sine function to use will be based solely on whether the user entered a 'd' or not (a 'd' means degrees, so sind is used; otherwise, for any other character the default of radians is assumed, so sin is used)
- will print the result.

Here are examples of running the script:

```
>> printsindegorrrad
Enter the angle: 45
(r)adians (the default) or (d)egrees: d
The sin is 0.71

>> printsindegorrrad
Enter the angle: pi
(r)adians (the default) or (d)egrees: r
The sin is 0.00
```

One application of an **if-else** statement is to check for errors in the inputs to a script (this is called **error-checking**). For example, an earlier script prompted the user for and then used to calculate the area of a circle. However, it did not check to make sure that the radius was valid (e.g., a positive number). Here is a modified script that checks the radius:

```
% checkradius.m
% This script calculates the area of a circle
% It error-checks the user's radius
radius = input('Please enter the radius: ');
if radius < 0
    fprintf('Sorry, %.2f is not a valid radius\n',radius)
else
    area = calcarea(radius);
    fprintf('For a circle with a radius of %.2f,',radius)
    fprintf(' the area is %.2f\n',area)
end
```

Examples of running this script when the user enters invalid and then valid radii are shown as follows:

```
>> checkradius
Please enter the radius: -4
Sorry, -4.00 is not a valid radius

>> checkradius
Please enter the radius: 5.5
For a circle with a radius of 5.50, the area is 95.03
```

The **if-else** statement in this example chooses between two actions: printing an error message, or using the radius to calculate the area and then printing out the result. Note that the action of the **if** clause is a single statement, whereas the action of the **else** clause is a group of three statements.

## 4.3 NESTED IF-ELSE STATEMENTS

The **if-else** statement is used to choose between two actions. To choose from among more than two actions the **if-else** statements can be **nested**, meaning one statement inside of another. For example, consider implementing the following continuous mathematical function y = f(x):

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

By using a nested `if-else` to choose from among the three possibilities, not all conditions must be tested as they were in the previous example. In this case, if `x` is less than -1, the statement to assign 1 to `y` is executed and the `if-else` statement is completed so no other conditions are tested. If, however, `x` is not less than -1, then the `else` clause is executed. If the `else` clause is executed, then we already know that `x` is greater than or equal to -1 so that part does not need to be tested.

Instead, there are only two remaining possibilities: either `x` is less than or equal to 2 or it is greater than 2. An `if-else` statement is used to choose between those two possibilities. So, the action of the `else` clause was another `if-else` statement. Although it is long, all of the above code is one `if-else` statement, a nested `if-else` statement. The actions are indented to show the structure of the statement. Nesting `if-else` statements in this way can be used to choose from among 3, 4, 5, 6, ... the possibilities are practically endless!

This is actually an example of a particular kind of nested `if-else` called a `cascading if-else` statement. This is a type of nested `if-else` statement in which the conditions and actions cascade in a stair-like pattern.

Not all nested `if-else` statements are cascading. For example, consider the following (which assumes that a variable `x` has been initialized):

```
if x > 0
    if x < 4
        disp('a')
    else
        disp('b')
    end
else
    disp('c')
end
```

### 4.3.1 The elseif Clause

### THE PROGRAMMING CONCEPT

In some programming languages, choosing from multiple options means using nested `if-else` statements. However, MATLAB has another method of accomplishing this using the `elseif` clause.
