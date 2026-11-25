
## LISTING 6.5 Continued

```
12: {
13:     std::cout << number * counter << " ";
14: }
15:
16:     std::cout << "\n";
17:
18:     return 0;
19: }
```

Here's sample output for the user input 11:

Enter a number: 11
The First 10 Multiples of 11:
11 22 33 44 55 66 77 88 99 110

The for statement on line 11 combines on one line the initialization of the integer variable counter, the test that counter is less than 11, and the action to increment counter all into one line. The body of the for statement is line 13.

> A common mistake is using a comma (,) instead of a semicolon (;) to separate the sections of a for statement, which results in a compiler error. Another common mistake is to place a semicolon (;) after the closing parenthesis of the for statement. This makes the loop do nothing but loop. Because there are times it makes sense to do this, the compiler does not report an error.

## Advanced Power for Loops

A for loop can be powerful and flexible. It is not uncommon to initialize more than one variable, test a compound logical expression, and execute more than one statement.

When the initialization and action sections contain more than one statement, they are separated by commas. Here's an example:
for (int x = 0, y = 0; x < 10; x++, y++)
{
    std::cout << x * y << "\n";
}

This loop has an initialization section that sets up two integer variables: x and y. Take note of the comma between the two declarations.

The loop's test section tests whether x < 10.

The loop's action section increments both integer variables, using a comma between the statements.

The body of the loop displays the product of multiplying the variables together.

Each section of a for loop also can be empty. The semicolons are still there to separate sections, but some of them contain no code. Here's an example:

```
int x = 0;
int y = 0;
for ( ; x < 10; x++, y++)
{
    std::cout << x * y << "\n";
}
```

## Nested Loops

Loops can be nested with one loop sitting in the body of another. The inner loop will be executed in its entirety for every execution of the outer loop.

The BoxMaker program in Listing 6.6 uses one for loop nested inside another to display a box made of a user-selected character with user-selected height and width.

## LISTING 6.6 The Full Text of BoxMaker.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:     int rows, columns;
6:     char character;
7:
8:     std::cout << "How many rows? ";
9:     std::cin >> rows;
10:    std::cout << "How many columns? ";
11:    std::cin >> columns;
12:    std::cout << "What character to display? ";
13:    std::cin >> character;
14:
15:    std::cout << "\n";
16:    for (int i = 0; i < rows; i++)
17:    {
18:        for (int j = 0; j < columns; j++)
19:        {
20:            std::cout << character;
21:        }
22:        std::cout << "\n";
23:    }
    return 0;
}
```

When you run the program, you are asked to select the row and column width of the rectangle. Next, you're asked what character to use when drawing the box.

Here's output for a 10-by-15 rectangle made up of asterisks:

```
How many rows? 10
How many columns? 15
What character? *
***************
***************
***************
***************
***************
***************
***************
***************
***************
***************
```
```
**********
**********
**********
**********
**********
**********
**********
**********
```

The first for loop, on line 16, initializes a counter named i to 0 and then the body of the loop is run.

On line 18, the first line of the outer for loop, there's an inner for loop is established.
This line initializes a counter named j to 0, and the body of the inner for loop is
executed. On line 20, the chosen character is printed, and control returns to the
header of the inner for loop.

The inner for loop is only one statement (the displaying of the character). The condition is tested (j < columns); if it evaluates to true, j is incremented and the next character is displayed. This continues until j equals the number of columns.

When the inner for loop fails its test, in the preceding example after 15 asterisks are printed, execution falls through to line 22, and a new line is printed. The outer for loop now returns to its header, where its condition (i < rows) is tested. If this evaluates to true, i is incremented and the body of the loop is executed.

In the second iteration of the outer for loop, the inner for loop is started over. Thus,
j is reinitialized to 0, and the entire inner loop is run again.

When you use a nested loop, the inner loop is executed for each iteration of the outer
loop. Therefore, the character is printed columns times for each row.

## switch Statements

When you use a series of if or if-else conditionals on the same variable, your C++
code can become excessively confusing and cumbersome. An alternative is to use
switch, a conditional that tests one expression for multiple values to decide which of
several blocks of code to execute.

A switch statement consists of the keyword switch followed by an expression to test,
one or more case sections with possible values of that expression, and possibly a
default section when no case matches.

The following switch statement displays a singular or plural ending to the word
"zombie," depending on how many zombies you have killed:

```
std::cout << "You have killed " << zombies << " zombie";
switch (zombies)
{
case 0:
    std::cout << "s\n";
    break;
case 1:
    std::cout << " \n";
    break;
default:
    std::cout << "s\n";
}
```

The switch expression is the variable zombies. The two case sections catch different values of zombies. If the value is 0, the letter s makes the display text "You have killed 0 zombies" with the trailing s. If the value is 1, the text is "You have killed 1 zombie" with no trailing s.

The default section handles all other values for zombies, displaying "You have killed" followed by the number and the word zombies.

The evaluation in the case sections of a switch statement can be only for equality. There's no way to test relational operators or Boolean operations. If one of the case values matches the expression, execution jumps to those statements and continues to the end of the switch block unless a break statement is encountered. If nothing matches, execution branches to the optional default statement. If there is no default and no matching value, execution falls through the switch statement, and the statement ends.

> It's good programming practice to have a default case in switch statements even when you don't have a reason to employ one. The default can be used to display an error when a value defies your expectation and doesn't match any of the case sections.

In the preceding example, each case section ends with a break statement that exits the switch statement. If there is no break statement at the end of a case section, execution falls through to the next case, and its section is executed also. Although it comes in handy in limited situations to execute multiple cases, in most situations you will want a break ending each section.

The BadTeacher program in Listing 6.7 uses a switch statement to deliver a custom comment to a student in response to the grade received on a test.

## LISTING 6.7 The Full Text of BadTeacher.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:     char grade;
6:     std::cout << "Enter your letter grade (ABCDF): ";
7:     std::cin >> grade;
8:
9:     switch (grade)
10:    {
11:        case 'A':
12:            std::cout << "Finally!\n";
13:        break;
14:        case 'B':
15:            std::cout << "You can do better!\n";
16:        break;
17:        case 'C':
18:            std::cout << "I'm disappointed in you!\n";
19:        break;
20:        case 'D':
21:            std::cout << "You're not smart!\n";
22:        break;
23:        case 'F':
24:            std::cout << "Get out of my sight!\n";
25:        break;
26:        default:
27:            std::cout << "That's not even a grade!\n";
28:        break;
29:    }
30:    return 0;
```

This program asks a user to report a letter grade of A, B, C, D, or F and then responds to this input with an abusive response. Here are three examples of output:

Enter your letter grade (ABCDF): C
I'm disappointed in you!

Enter your letter grade (ABCDF): F
Get out of my sight!

Enter your letter grade (ABCDF): Z
That's not even a grade!

The user is prompted for a letter. That letter is tested in the switch statement in line 8. The case statement on line 10 tests for the character 'A'. If it's a match, line 11 is executed, and the comment "Finally!" is displayed, and the break on the following line ends the statement.

The other four letter grades are tested in their own case sections. If none of these matches, the default section on lines 25-27 is executed.

## Summary

The loops and conditionals you learned about during this hour add considerable brainpower to C++ programs.

The while loop runs a block of code until a condition is no longer true. If the condition is never true, the code is never executed.
