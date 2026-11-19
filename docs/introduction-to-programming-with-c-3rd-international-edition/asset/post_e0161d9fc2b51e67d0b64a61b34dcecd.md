
The braces can be omitted if they enclose a single statement. For example, the following statements are equivalent.

![](img/ee1edca5e149dc7b6a059a942086b278_99_0.png)

Listing 3.1 gives a program that prompts the user to enter an integer. If the number is a multiple of 5, display HiFive. If the number is even, display HiEven.

### LISTING 3.1 SimpleIfDemo.cpp

```
#include <iostream>
using namespace std;

int main()
{
   // Prompt the user to enter an integer
   int number;

   cout << "Enter an integer: ";
   cin >> number; // enter input

   if (number % 5 == 0) // check 5
      cout << "HiFive" << endl;

   if (number % 2 == 0) // check even
      cout << "HiEven" << endl;

   return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_99_1.png)

The program prompts the user to enter an integer (line 9) and displays HiFive if it is a multiple of 5 (lines 11–12) and HiEven if it is even (lines 14–15).

- 3.4 Write an if statement that assigns 1 to x if y is greater than 0.
- 3.5 Write an if statement that increases pay by 3% if score is greater than 90.

- 3.6 What is wrong in the following code?

```
if radius >= 0
{
    area = radius * radius * PI;
    cout << "The area for the circle of " <<
        " radius " << radius << " is " << area;
}
```

## 3.4 Two-Way if-else Statements

> Key Point
> An if-else statement decides which statements to execute based on whether the condition is true or false.

A one-way if statement performs an action if the specified condition is true. If the condition is false, nothing is done. But what if you want to perform an alternative action when the condition is false? You can use a two-way if statement. A two-way if-else statement specifies different actions, depending on whether the condition is true or false.

Here is the syntax for a two-way if-else statement:

```
if (boolean-expression)
{
    statement(s)-for-the-true-case;
}
else
{
    statement(s)-for-the-false-case;
}
```

The flowchart of the statement is shown in Figure 3.2.

![](img/ee1edca5e149dc7b6a059a942086b278_100_0.png)

FIGURE 3.2 An if-else statement executes statements for the true case if the Boolean-expression evaluates to true; otherwise, statements for the false case are executed.

If the boolean-expression evaluates to true, the statement(s) for the true case is executed; otherwise, the statement(s) for the false case is executed. For example, consider the following code:

- two-way if-else statement

```
if (radius >= 0)
{
    area = radius * radius * PI;
    cout << "The area for the circle of radius " <<
     radius << " is " << area;
}
else
{
cout << "Negative radius";
}
```

If radius >= 0 is true, area is computed and displayed; if it is false, the message "Negative radius" is displayed.

As usual, the braces can be omitted if they enclose only one statement. Therefore, in the preceding example, the braces enclosing the cout << "Negative radius" statement can be omitted.

Here is another example of the if-else statement. The example checks whether a number is even or odd, as follows:

```
if (number % 2 == 0)
cout << number << " is even.";
else
cout << number << " is odd.";
```

- 3.7 Write an if statement that increases pay by 3% if score is greater than 90, otherwise increases pay by 1%.

- 3.8 What is the printout of the code in (a) and (b) if number is 30? What if number is 35?

```
if (number % 2 == 0)
cout << number << " is even." << endl;
cout << number << " is odd." << endl;
```

```
if (number % 2 == 0)
cout << number << " is even." << endl;
else
cout << number << " is odd." << endl;
```

## 3.5 Nested if and Multi-Way if-else Statements

An if statement can be inside another if statement to form a nested if statement.

The statement in an if or if-else statement can be any legal C++ statement, including another if or if-else statement. The inner if statement is said to be nested inside the outer if statement. The inner if statement can contain another if statement; in fact, there is no limit to the depth of the nesting. For example, the following is a nested if statement:

```
if (i > k)
{
if (j > k)
cout << "i and j are greater than k" << endl;
}
else
cout << "i is less than or equal to k" << endl;
```

The if (j > k) statement is nested inside the if (i > k) statement.

The nested if statement can be used to implement multiple alternatives. For example, the statement given in Figure 3.3a assigns a letter grade to the variable grade according to the score, with multiple alternatives.

```
if (score >= 90.0)
    cout << "Grade is A";
else
    if (score >= 80.0)
        cout << "Grade is B";
    else
        if (score >= 70.0)
            cout << "Grade is C";
        else
            if (score >= 60.0)
                cout << "Grade is D";
            else
                cout << "Grade is F";
```

```
if (score >= 90.0)
    cout << "Grade is A";
else if (score >= 80.0)
    cout << "Grade is B";
else if (score >= 70.0)
    cout << "Grade is C";
else if (score >= 60.0)
    cout << "Grade is D";
else
    cout << "Grade is F";
```

Equivalent

This is better

Figure 3.3 A preferred format for multiple alternatives is shown in (b) using a multi-way if-else statement.

The execution of this if statement proceeds as shown in Figure 3.4. The first condition (score >= 90.0) is tested. If it is true, the grade is A. If it is false, the second condition (score >= 80.0) is tested. If the second condition is true, the grade is B. If that condition is false, the third condition and the rest of the conditions (if necessary) are tested until a condition is met or all the conditions are false. In the latter case, the grade is F. Note that a condition is tested only when all the conditions that come before it are false.

![](img/ee1edca5e149dc7b6a059a942086b278_102_0.png)

Figure 3.4 You can use a multi-way if-else statement to assign a grade.

The if statement in Figure 3.3a is equivalent to the if statement in Figure 3.3b. In fact, Figure 3.3b is the preferred coding style for multiple alternative if statements. This style, called multi-way if-else statements, avoids deep indentation and makes the program easy to read.

- 3.9 Suppose x = 3 and y = 2; show the output, if any, of the following code. What is the output if x = 3 and y = 4? What is the output if x = 2 and y = 2? Draw a flowchart of the code.

```
if (x > 2)
{
    if (y > 2)
    {
    int z = x + y;
    cout << "z is " << z << endl;
    }
}
else
cout << "x is " << x << endl;
```

- 3.10 Suppose x = 2 and y = 3. Show the output, if any, of the following code. What is the output if x = 3 and y = 2? What is the output if x = 3 and y = 3?

```
if (x > 2)
if (y > 2)
{
int z = x + y;
cout << "z is " << z << endl;
}
else
cout << "x is " << x << endl;
```

- 3.11 What is wrong in the following code?

```
if (score >= 60.0)
cout << "Grade is D";
else if (score >= 70.0)
cout << "Grade is C";
else if (score >= 80.0)
cout << "Grade is B";
else if (score >= 90.0)
cout << "Grade is A";
else
cout << "Grade is F";
```

## 3.6 Common Errors and Pitfalls

Forgetting necessary braces, misplacing semicolons in an if statement, mistaking == for =, and dangling else clauses are common errors in selection statements. Duplicated statements in if-else statements and testing equality of double values are common pitfalls.

### Common Error 1: Forgetting Necessary Braces

The braces can be omitted if the block contains a single statement. However, forgetting the braces when they are needed for grouping multiple statements is a common programming error. If you modify the code by adding new statements in an if statement without braces, you will have to insert the braces. For example, the following code in (a) is wrong. It should be written with braces to group multiple statements, as shown in (b).

```
if (radius >= 0)
area = radius * radius * PI;
cout << "The area "
<< " is " << area;
```

```
if (radius >= 0) {
area = radius * radius * PI;
cout << "The area "
<< " is " << area;
}
```

In (a), the console output statement is not part of the if statement. It is the same as the following code:

```
if (radius >= 0)
area = radius * radius * PI;
cout << "The area "
<< " is " << area;
```

Regardless of the condition in the if statement, the console output statement is always executed.

### Common Error 2: Wrong Semicolon at the if Line

Adding a semicolon at the end of an if line, as shown in (a) below, is a common mistake.

```
if (radius >= 0);
{
area = radius * radius * PI;
cout << "The area "
<< " is " << area;
}
```

```
if (radius >= 0);
{
area = radius * radius * PI;
cout << "The area "
<< " is " << area;
}
```

This mistake is hard to find, because it is neither a compile error nor a runtime error; it is a logic error. The code in (a) is equivalent to that in (b) with an empty body.

### Common Error 3: Mistakenly Using = for ==

The equality testing operator is two equal signs (==). In C++, if you mistakenly use = for ==, it will lead to a logic error. Consider the following code:

```
if (count = 3)
cout << "count is zero" << endl;
else
cout << "count is not zero" << endl;
```

It always displays "count is zero", because count = 3 assigns 3 to count and the assignment expression is evaluated to 3. Since 3 is a nonzero value, it is interpreted as a true condition by the if statement. Recall that any nonzero value evaluates to true and zero value evaluates to false.
