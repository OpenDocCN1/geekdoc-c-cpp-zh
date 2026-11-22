# Output:

```
x * 2 = 20
y + 2 = 10
z - 2 = 7
```

In Listing 12, the *, +=, and -= arithmetic assignment operators have been used. The x, y, and z variables are declared in the program and initialized with the values 10, 8, 9, respectively. Then, the *= arithmetic assignment operator is used with the x variable to multiply the value of x by 2. Similarly, the += and -= arithmetic assignment operators are used with the y and z variables to add and subtract 2 from the variables.

Let's learn about the relational operator in the next subsection.

# Relational Operator

Relational operators are used to create expressions that evaluates to true or false, and you can use those expressions in conditional statements, such as the if statement or as the test expressions in the loop statements. Table 8 explains the relational operators present in C++:

| Operator | Meaning | Associativity |
| :--- | :--- | :--- |
| > | Greater than | Left to right |
| < | Less than | Left to right |
| >= | Greater than equal to | Left to right |
| <= | Less than equal to | Left to right |
| == | Equality | Left to right |
| != | Inequality | Left to right |

Listing 13 shows the RelationalEx.cpp file that uses the relational operators and and if-else statement to check whether the value stored in a variable is greater than 0 or not (you can find the RelationalEx.cpp file on the CD in the code/chapter 2 folder):

# Listing 13: Using the < Relational Operator

```
#include <iostream.h>

int main()
{
    int budget = 1;
    if (budget < 0)
    {
        cout << "budget is less than 0" << endl;
    }
    else
    {
        cout << "budget is greater than 0" << endl;
    }
    return 0;
}
```