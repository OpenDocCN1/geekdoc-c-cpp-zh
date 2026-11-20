Suppose that billingAmount is a double variable, which denotes the amount you need to pay to the department store. If you pay the full amount, you get $10.00 or 1% of the billingAmount, whichever is smaller, as a credit on your next bill; if you pay at least 50% of the billingAmount, the penalty is 5% of the balance; if you pay at least 20% of the billingAmount and less than 50% of the billingAmount, the penalty is 10% of the balance; otherwise, the penalty is 20% of the balance. Design an algorithm that prompts the user to enter the billing amount and the desired payment. The algorithm then calculates and outputs the credit or the remaining balance. If the amount is not paid in full, the algorithm should also output the penalty amount. (3)

# PROGRAMMING EXERCISES

+   Write a program that prompts the user to input a number. The program should then output the number and a message saying whether the number is positive, negative, or zero.

+   Write a program that prompts the user to input three numbers. The program should then output the numbers in ascending order.

+   Write a program that prompts the user to input an integer between 0 and 35. If the number is less than or equal to 9, the program should output the number; otherwise, it should output A for 10, B for 11, C for 12 . . . and Z for 35. (Hint: Use the cast operator, static_cast<char> ( ), for numbers => 10 .)

+   The statements in the following program are in incorrect order. Rearrange the statements so that they prompt the user to input the shape type (rectangle, circle, or cylinder) and the appropriate dimension of the shape. The program then outputs the following information about the shape: For a rectangle, it outputs the area and perimeter; for a circle, it outputs the area and circumference; and for a cylinder, it outputs the volume and surface area. After rearranging the statements, your program should be properly indented.

```
using namespace std;
#include <iostream>
int main()
{
    string shape;
    double height;
    #include <string>
    cout << "Enter the shape type: (rectangle, circle, cylinder) ",
    cin >> shape;
    cout << endl;
```