
## Program 3-37 (continued)

## Sample Run with User Input Shown in Bold

Enter the following information and I'll tell you a story.

```
Your name: Joe[Enter]
The name of a city: Honolulu[Enter]
A physical activity (e.g. jogging, playing baseball): scuba diving[Enter]
An animal: bear[Enter]
A food or product you can buy: potato chips[Enter]
An adjective noun (e.g. blue car): dish rag[Enter]
A number between 10 and 50: 20[Enter]
A number between 0 and 15: 10[Enter]
```

There once was a person named Joe who lived in Honolulu
and who loved scuba diving. At the age of 20, Joe graduated
from high school and went to work in a potato chips factory.
Joe got married and had 10 children and a pet bear named dish rag.
Every weekend the family and dish rag had fun scuba diving together.

Try running this program with a variety of inputs. Then try modifying it to make up new stories.

## Review Questions and Exercises

### Short Answer

- 1. Assume a string object has been defined as follows:

  string description;

  A) Write a cin statement that reads in a one word description.
  B) Write a statement that reads in a description that can contain multiple words separated by blanks.

- 2. Write a definition statement for a character array large enough to hold any of the following strings:

  "Billy Bob's Pizza"
  "Downtown Auto Supplies"
  "Betty Smith School of Architecture"
  "ABC Cabinet Company"

- 3. Assume the array name is defined as follows:

  char name[25];

  A) Using a stream manipulator, write a cin statement that will read a string into
  name, but will read no more characters than name can hold.
  B) Using the getline function, write a cin statement that will read a string into
  name but that will read no more characters than name can hold.

- 4. Assume the following variables are defined:

```
int age;
double pay;
char section;
```

Write a single cin statement that will read input into each of these variables.

- 5. What header files must be included in the following program?

```
int main()
{
    double amount = 89.7;
    cout << fixed << showpoint << setprecision(1);
    cout << setw(8) << amount << endl;
    return 0;
}
```

- 6. Write a definition statement for a character array named city. It should be large enough to hold a string 30 characters in length.

- 7. Assume the following preprocessor directive appears in a program:
#define SIZE 12
How will the preprocessor rewrite the following lines?
A) price = SIZE * unitCost;
B) cout << setw(SIZE) << 98.7;
C) cout << SIZE;

| Expression | Value |
| :--- | :--- |
| 28 / 4 - 2 | |
| 6 + 12 * 2 - 8 | |
| 4 + 8 * 2 | |
| 6 + 17 % 3 - 2 | |
| 2 + 22 * (9 - 7) | |
| (8 + 7) * 2 | |
| (16 + 7) % 2 - 1 | |
| 12 / (10 - 6) | |
| (19 - 3) * (2 + 2) / 4 | |

- 9. Write C++ expressions for the following algebraic expressions:
A) a = 12x
B) z = 5x + 14y + 6k
C) y = x^4
D) g = (h + 12) / 4k
E) g = a^3 / b^2 k^4

- 10. Assume a program has the following variable definitions

```
int units;
float mass;
double weight;
```

and the following statement:

```
weight = mass * units;
```

Which automatic data type conversions will take place?

- 11. Assume a program has the following variable definitions

```
int a, b = 2;
double c = 4.3;
```

and the following statement:

```
a = b * c;
```

What value will be stored in a?

- 12. Assume that qty and salesReps are both integers. Use a type cast expression to rewrite the following statement so it will no longer perform integer division.

```
unitsEach = qty / salesReps;
```

- 13. Rewrite the following variable definition so the variable is a named constant with the value 12.

```
int rate;
```

- 14. Complete the following table by writing statements with combined assignment operators in the right-hand column. The statements should be equivalent to the statements in the left-hand column.

| Statements with Assignment Operator | Statements with Combined Assignment Operator |
| :--- | :--- |
| x = x + 5; | |
| total = total + subtotal; | |
| dist = dist / rep; | |
| ppl = ppl * period; | |
| inv = inv - shrinkage; | |
| num = num & 2; | |

- 15. Write a multiple assignment statement that can be used instead of the following group of assignment statements:

```
east = 1;
west = 1;
north = 1;
south = 1;
```

- 16. Replace the following statements with a single statement that initializes sum to 0 at the time it is defined.

```
int sum;
sum = 0;
```

- 17. Is the following code legal? Why or why not?

```
const int DAYS_IN_WEEK;
DAYS_IN_WEEK = 7;
```

- 18. Write a cout statement so the variable divSales is displayed in a field of eight spaces, in fixed-point notation, with a decimal point and two decimal digits.

- 19. Write a cout statement so the variable profit is displayed in a field of 12 spaces, in fixed-point notation, with a decimal point and four decimal digits.

- 20. What header file must be included

  A) to perform mathematical functions like sqrt?
  B) to use cin and cout?
  C) to use stream manipulators like setprecision?

### Algorithm Workbench

- 21. A bowling alley is offering a prize to the bowler whose average score from bowling three games is the lowest. Write a pseudocode algorithm for a program that inputs three bowling scores and calculates and displays their average.

- 22. Pet World offers a 15% discount to senior citizens. Write a pseudocode algorithm for a program that inputs the amount of a sale, then calculates and displays both the amount the customer saves and the amount they must pay.

- 23. A retail store grants its customers a maximum amount of credit. Each customer's available credit is his or her maximum amount of credit minus the amount of credit used. Write a pseudocode algorithm for a program that asks for a customer's maximum credit and amount of credit used, then calculates and displays the customer's available credit.

- 24. Little Italy Pizza charges $12.00 for a 12-inch diameter sausage pizza and $14.00 for a 14-inch diameter sausage pizza. Write the pseudocode for an algorithm that calculates and displays how much each of these earns the establishment per square inch of pizza sold. (Hint: you will need to first calculate how many square inches there are in each pizza.)

### Predict the Output

- 25. Trace the following programs and tell what each will display. (Some require a calculator.)

  A) (Assume the user enters 38711. Use a calculator.)

```
#include <iostream>
using namespace std;

int main()
{
   double salary, monthly;
   cout << "What is your annual salary? ";
   cin >> salary;
   monthly = static_cast<int>(salary) / 12;
   cout << "Your monthly wages are " << monthly << endl;
   return 0;
}
```

  B)

```
#include <iostream>
using namespace std;

int main()
{
   long x, y, z;
   x = y = z = 4;
   x += 2;
   y -= 1;
   z *= 3;
   cout << x << " " << y << " " << z << endl;
   return 0;
}
```

  C)

```
#include <iostream>
using namespace std;
#define WHO "Columbus"
#define DID "sailed"
#define WHAT "the ocean blue."

int main()
{
   const int WHEN = 1492;
   cout << "In " << WHEN << " " << WHO << " "
   << DID << " " << WHAT << endl;
   return 0;
}
```

- 26. A) (Assume the user enters George Washington.)

```
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;
int main()
{
   string userInput;

   cout << "What is your name? ";
   cin >> userInput;
   cout << "Hello " << userInput << endl;
   return 0;
}
```

  B) (Assume the user enters George Washington.)

```
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

int main()
{
   string userInput;

   cout << "What is your name? ";
   getline(cin, userInput);
   cout << "Hello " << userInput << endl;
   return 0;
}
```

  C) (Assume the user enters 36720152. Use a calculator.)

```
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   long seconds;
   double minutes, hours, days, months, years;

   cout << "Enter the number of seconds that have\n";
   cout << "elapsed since some time in the past and\n";
   cout << "I will tell you how many minutes, hours,\n";
   cout << "days, months, and years have passed: ";
   cin >> seconds;
   minutes = seconds / 60;
   hours = minutes / 60;
   days = hours / 24;
   years = days / 365;
   months = years * 12;

   cout << fixed << showpoint << setprecision(4) << left;
   cout << "Minutes: " << setw(6) << minutes << endl;
   cout << "Hours: " << setw(6) << hours << endl;
   cout << "Days: " << setw(6) << days << endl;
   cout << "Months: " << setw(6) << months << endl;
   cout << "Years: " << setw(6) << years << endl;
   return 0;
}
```

### Find the Errors

- 27. Each of the following programs has some errors. Locate as many as you can.

```
A) using namespace std;
int main()
{
   double number1, number2, sum;
```
