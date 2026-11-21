
## SELF-TEST EXERCISES

- 5. What output will be produced by the following code, when embedded in a complete program?

```cpp
int x = 2;
cout << "Start\n";
if (x <= 3)
    if (x == 3)
        cout << "Hello from the second if.\n";
    else
        cout << "Hello from the else.\n";
cout << "End\n";
cout << "Start again\n";
if (x > 3)
    if (x != 0)
        cout << "Hello from the second if.\n";
    else
        cout << "Hello from the else.\n";
cout << "End again\n";
```

- 6. What output will be produced by the following code, when embedded in a complete program?

```cpp
int extra = 2;
if (extra < 0)
    cout << "small";
else if (extra == 0)
    cout << "medium";
else
    cout << "large";
```

- 7. What would be the output in Self-Test Exercise 6 if the assignment were changed to the following?

```cpp
int extra = -37;
```

- 8. What would be the output in Self-Test Exercise 6 if the assignment were changed to the following?

```cpp
int extra = 0;
```

- 9. What output will be produced by the following code, when embedded in a complete program?

```cpp
int x = 200;
cout << "Start\n";
if (x < 100)
    cout << "First Output.\n";
else if (x > 10)
    cout << "Second Output.\n";
else
    cout << "Third Output.\n";
cout << "End.\n";
```

- 10. What would be the output in Self-Test Exercise 9 if the Boolean expression (x > 10) were changed to (x > 100)?

- 11. What output will be produced by the following code, when embedded in a complete program?

```cpp
int x = SOME_CONSTANT;
cout << "Start.\n";
if (x < 100)
    cout << "First Output.\n";
else if (x > 100)
    cout << "Second Output.\n";
else
    cout << x << endl;
cout << "End\n";
```

SOME_CONSTANT is a constant of type int. Assume that neither “First Output.” nor “Second Output.” is output. So, you know the value of x is output.

- 12. Write a multiway if-else statement that classifies the value of an int variable n into one of the following categories and writes out an appropriate message:
  - n < 0 or 0 <= n <= 100 or n > 100

- 13. Given the following declaration and output statement, assume that this has been embedded in a correct program and is run. What is the output?

```cpp
enum Direction { N, S, E, W };
//...
cout << W << " " << E << " " << S << " " << endl;
```

- 14. Given the following declaration and output statement, assume that this has been embedded in a correct program and is run. What is the output?

```cpp
enum Direction { N = 5, S = 7, E = 1, W };
//...
cout << W << " " << E << " " << S << " " << endl;
```

## The switch Statement

You have seen if-else statements used to construct multiway branches. The switch statement is another kind of C++ statement that also implements multiway branches. A sample switch statement is shown in Display 3.6. This particular switch statement has four regular branches and a fifth branch for illegal input. The variable grade determines which branch is executed. There is one branch for each of the grades 'A', 'B', and 'C'. The grades 'D' and 'F' cause the same branch to be taken, rather than having a separate action for each of 'D' and 'F'. If the value of grade is any character other than 'A', 'B', 'C', 'D', or 'F', then the cout statement after the identifier default is executed.

### DISPLAY 3.6 A switch Statement (part 1 of 2)

```cpp
//Program to illustrate the switch statement.
#include <iostream>
using namespace std;
int main( )
{
   char grade;
   cout << "Enter your midterm grade and press Return: ";
   cin >> grade;
   switch (grade)
   {
      case 'A':
         cout << "Excellent. "
            << "You need not take the final.\n";
      case 'B':
      case 'B':
         cout << "Very good. ";
         grade = 'A';
         cout << "Your midterm grade is now "
            << grade << endl;
      break;
      case 'C':
         cout << "Passing.\n";
      break;
      case 'D':
      case 'F':
         cout << "Not good. "
            << "Go study.\n";
      break;
      default:
         cout << "That is not a possible grade.\n";
   }
   cout << "End of program.\n";
   return 0;
}
```

### DISPLAY 3.6 A switch Statement (part 2 of 2)

### Sample Dialogue 1

```
Enter your midterm grade and press Return: A
Excellent. You need not take the final.
End of program.
```

### Sample Dialogue 2

```
Enter your midterm grade and press Return: B
Very good. Your midterm grade is now A.
End of program.
```

### Sample Dialogue 3

```
Enter your midterm grade and press Return: D
Not good. Go study.
End of program.
```

### Sample Dialogue 4

```
Enter your midterm grade and press Return: E
That is not a possible grade.
End of program.
```

![](img/5a11fc34633840a56950175c34ea4b9c_160_0.png)

The syntax and preferred indenting pattern for the `switch` statement are shown in the `switch` statement in Display 3.6 and in the box entitled "switch Statement."

When a `switch` statement is executed, one of a number of different branches is executed. The choice of which branch to execute is determined by a **controlling expression** given in parentheses after the keyword `switch`. The controlling expression in the sample `switch` statement shown in Display 3.6 is of type `char`. The controlling expression for a `switch` statement must always return either a `bool` value, an `enum` constant, one of the integer types, or a character. When the `switch` statement is executed, this controlling expression is evaluated and the computer looks at the constant values given after the various occurrences of the `case` identifiers. If it finds a constant that equals the value of the controlling expression, it executes the code for that `case`. For example, if the expression evaluates to `'B'`, then it looks for the following and executes the statements that follow this line:

```
case 'B':
```

Notice that the constant is followed by a colon. Also note that you cannot have two occurrences of case with the same constant value after them, since that would be an ambiguous instruction.

A break statement consists of the keyword break followed by a semicolon. When the computer executes the statements after a case label, it continues until it reaches a break statement. When the computer encounters a break statement, the switch statement ends. If you omit the break statements, then after executing the code for one case, the computer will go on to execute the code for the next case.

Note that you can have two case labels for the same section of code. In the switch statement in Display 3.6, the same action is taken for the values 'D' and 'F'. This technique can also be used to allow for both upper- and lowercase letters. For example, to allow both lowercase 'a' and uppercase 'A' in the program in Display 3.6, you can replace

```
case 'A':
    cout << "Excellent. "
         << "You need not take the final.\n";
    break;
```

with the following:

```
case 'A':
case 'a':
    cout << "Excellent. "
         << "You need not take the final.\n";
    break;
```

Of course, the same can be done for all the other letters.

If no case label has a constant that matches the value of the controlling expression, then the statements following the default label are executed. You need not have a default section. If there is no default section and no match is found for the value of the controlling expression, then nothing happens when the switch statement is executed. However, it is safest to always have a default section. If you think your case labels list all possible outcomes, then you can put an error message in the default section. This is what we did in Display 3.6.

![](img/5a11fc34633840a56950175c34ea4b9c_161_0.png)

```
case Constant_2:
    Statement_Sequence_2
    break;
    .
    .
    .
case Constant_n:
    Statement_Sequence_n
    break;
default:
    Default_Statement_Sequence
}
```

### EXAMPLE

```cpp
int vehicle_class;
cout << "Enter vehicle class: ";
cin >> vehicle_class;

switch (vehicle_class)
{
    case 1:
        cout << "Passenger car.";
        toll = 0.50;     if you forget this break,
        break; ----------> then passenger cars will
                           pay $1.50
    case 2:
        cout << "Bus.";
        toll = 1.50;
        break;

    case 3:
        cout << "Truck.";
        toll = 2.00;
        break;

default:
    cout << "Unknown vehicle class!";
}
```

### PITFALL Forgetting a break in a switch Statement

If you forget a break in a switch statement, the compiler will not issue an error message. You will have written a syntactically correct switch statement, but it will not do what you intended it to do. Consider the switch statement in the box entitled “switch Statement.” If a break statement were omitted, as indicated by the arrow, then when the variable vehicle_class has the value 1, the case labeled

```
case 1:
```
