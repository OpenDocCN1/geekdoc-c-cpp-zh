# Possible modifications to this sample program that you can try as separate exercises:

+   * Get an integer value from the user and display a message indicating whether the value "might" be a prime number by determining whether it is evenly divisible by 2.
+   * Get an integer from the user and display a message indicating whether or not the value entered was in the range of 10 to 20 inclusive.
+   * Get an integer from the user and display a message indicating whether or not the value entered was in the range of -25 to 0 inclusive.
+   * Get a decimal number (a number with a fraction) from the user and display a message indicating whether or not the value entered was in the range of 10.6 to 20.23 inclusive.
+   * Get a decimal number (a number with a fraction) from the user and display a message indicating whether or not the value entered was in the range of 1.0 and 2.0 exclusive (that is, if it is 1.0 or 2.0 it isn't in the range).

ifelseExample3.cpp

```
// if-else Conditional Example 3

#include <iostream>

int main() {
int counter;

cout << "if-else Conditional Example 3" << endl << endl;

cout << "Enter a value: ";
cin >> counter;

// Example that includes multiple statements (block)
if (counter < 0) {
cout << "The number is negative, "
"so turn it to positive." << endl;
counter = -counter;
}
else {
cout << "The number is positive, so double it."
<< endl;
counter = counter + counter;
}

cout << endl << "Enter a number: ";
cin >> counter;
if (counter < 10)
if (counter < 5)
cout << "The number is less than 5." << endl;
else ; // do nothing -- "null else"
```