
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

![](img/c90b04008604404dac5baf37159858ca_162_0.png)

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

## EXAMPLE

```
int vehicle_class;
cout << "Enter vehicle class: ";
cin >> vehicle_class;

switch (vehicle_class)
{
    case 1:
        cout << "Passenger car. ";
        toll = 0.50;    // If you forget this break,
                        // then passenger cars will
                        // pay $1.50.
        break;
    case 2:
        cout << "Bus. ";
        toll = 1.50;
        break;
    case 3:
        cout << "Truck. ";
        toll = 2.00;
        break;
    default:
        cout << "Unknown vehicle class!";
}
```

## PITFALL Forgetting a break in a switch Statement

If you forgot a break in a switch statement, the compiler will not issue an error message. You will have written a syntactically correct switch statement, but it will not do what you intended it to do. Consider the switch statement in the box entitled “switch Statement”. If a break statement were omitted, as indicated by the arrow, then when the variable vehicle_class has the value 1, the case labeled case 1: would be executed as desired, but then the computer would go on to also execute the next case. This would produce a puzzling output that says the vehicle is a passenger car and then later says it is a bus; moreover, the final value of toll would be 1.50, not 0.50 as it should be. When the computer starts to execute a case, it does not stop until it encounters either a break or the end of the switch statement.

## Using switch Statements for Menus

The multiway if-else statement is more versatile than the switch statement, and you can use a multiway if-else statement anywhere you can use a switch statement. However, sometimes the switch statement is clearer. For example, the switch statement is perfect for implementing menus.

## DISPLAY 3.7 A Menu (part 1 of 2)

```cpp
//Program to give out homework assignment information.
#include <iostream>
using namespace std;

int main( )
{
   int choice;

   do
   {
      cout << endl
           << "Choose 1 to see the next homework assignment.\n"
           << "Choose 2 for your grade on the last assignment.\n"
           << "Choose 3 for assignment hints.\n"
           << "Choose 4 to exit this program.\n"
           << "Enter your choice and press Return: ";
      cin >> choice;

   switch(choice)
   {
      case 1:
         //code to display the next assignment on screen would go here.
         break;
      case 2:
         //code to ask for a student number and give the corresponding
         //grade would go here.
         break;
      case 3:
         //code to display a hint for the current assignment would go
//here.
break;
case 4:
    cout << "End of Program.\n";
    break;
default:
    cout << "Not a valid choice.\n"
         << "Choose again.\n";
}
} while (choice != 4);

return 0;
}
```

## Sample Dialogue

Choose 1 to see the next homework assignment.
Choose 2 for your grade on the last assignment.
Choose 3 for assignment hints.
Choose 4 to exit this program.
Enter your choice and press Return: 3

Assignment hints:
Analyze the problem.
Write an algorithm in pseudocode.
Translate the pseudocode into a C++ program.

Choose 1 to see the next homework assignment.
Choose 2 for your grade on the last assignment.
Choose 3 for assignment hints.
Choose 4 to exit this program.
Enter your choice and press Return: 4
End of Program.

The exact output will depend on the code inserted into the switch statement.

A menu in a restaurant presents a list of alternatives for a customer to choose from. A menu in a computer program does the same thing: It presents a list of alternatives on the screen for the user to choose from. Display 3.7 shows the outline of a program designed to give students information on homework assignments. The program uses a menu to let the student choose which information she or he wants. A more readable way to implement the menu actions is through functions. Functions are discussed in Chapter 4.

## Blocks

Each branch of a switch statement or of an if-else statement is a separate subtask. As indicated in the previous Programming Tip, it is often best to make the action of each branch a function call. That way the subtask for each branch can be designed, written, and tested separately. On the other hand, sometimes the action of one branch is so simple that you can just make it a compound statement. Occasionally, you may want to give this compound statement its own local variables. For example, consider the program in Display 3.8. It calculates the final bill for a specified number of items at a given price. If the sale is a wholesale transaction, then no sales tax is charged (presumably because the tax will be paid when the items are resold to retail buyers). If, however, the sale is a retail transaction, then sales tax must be added. An if-else statement is used to produce different calculations for wholesale and retail purchases. For the retail purchase, the calculation uses a temporary variable called subtotal, and so that variable is declared within the compound statement for that branch of the if-else statement.

As shown in Display 3.8, the variable subtotal is declared within a compound statement. If we wanted to, we could have used the variable name subtotal for something else outside of the compound statement in which it is declared. A variable that is declared inside a compound statement is local to the compound statement. Local variables are created when the compound statement is executed and are destroyed when the compound statement is completed. In other words, local variables exist only within the compound statement in which they are declared. Within a compound statement, you can use all the variables declared outside of the compound statement, as well as the local variables declared inside the compound statement.

## DISPLAY 3.8 Block with a Local Variable (part 1 of 2)

```
1 //Program to compute bill for either a wholesale or a retail purchase.
2 #include <iostream>
3 using namespace std;
4
5
6 int main()
7 {
8    const double TAX_RATE = 0.05; //5% sales tax
9    char sale_type;
10   int number;
11   double price, total;
12
13   cout << "Enter price $";
14   cin >> price;
