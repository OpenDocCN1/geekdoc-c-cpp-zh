# # Example of a Simple C Program

simpleExample.cpp

```
/* C Program Example - Course: C Programming
programmer: Don Retzlaff donr@unt.edu

C program to accept two numbers from user and
add the numbers together.
*/
#include <iostream> // include system information

int main() {
 int num1, num2, sum;

 // display initial program identification
 cout << "Simple C Program - Don Retzlaff "
 << "donr@unt.edu" << endl << endl;

 // prompt the user for input
 cout << "Please enter first number: ";
 cin >> num1;
 cout << "Please enter second number: ";
 cin >> num2;

 sum = num1 + num2;
 cout << "The sum is " << sum << endl;

 return 0;
}
```

Possible modifications to this sample program that you can try as separate exercises:

+   - Change the text in the comment section and in the code section so the program includes your name and email address rather than your instructor's.
+   - Change the input values to different numbers and verify that the program continues to produce the proper output for the numbers entered.
+   - Change the variable names in the program to "value1", "value2", and "result" (remember to change all references to the variables in the lines).
+   - Change one of the lines in the program so it no longer matches the syntax that we've discussed and compile the program to see the syntax error message; put the program back to its original, compilable state, and verify that it will compile successfully and produce the proper output.
+   - Change the program so it prompts the user to enter three values rather than two, and have the program find the sum of the three entered values.