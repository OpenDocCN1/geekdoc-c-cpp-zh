+   - Get two integer values from the user, add them together, and then display a message if the sum of the values entered was greater than or equal to 50.
+   - Get two integer values from the user, multiply them together, and then display a message if the product of the values entered was greater than 100.
+   - Get two integer values from the user and display the value of whichever of the two values in larger.
+   - Get two integer values from the user and display the value of whichever of the two values in smaller.
+   - Get two integer values from the user and indicate whether or not the two values are equal to each other.
+   - Get three integer values from the user and indicate the value of the smallest of the three values.
+   - Get three integer values from the user and indicate the value of the largest of the three values.
+   - Do similar exercises for float variables.
+   - Get two integer values from the user and display a message indicating whether the second number evenly divides into the first number (leaves no remainder).
+   - A tricky one: Get an integer value from the user, then display a message indicating whether the value entered was EVEN or ODD. (Hint: The modulo (remainder) operator might come in handy here.)

# ifelseExample2.cpp

```
// if-else Conditional Example 2
// This example includes compound-if comparisons

#include <iostream>

int main() {
  int counter;

  cout << "if-else Conditional Example 2" << endl << endl;

  cout << "Enter a number: ";
  cin >> counter;
  if (counter > 0 && counter < 100)
    cout << "The number is between 1 and 100." << endl;
  else
    cout << "The number is not between 1 and 100." << endl;

  cout << endl << "Enter a number: ";
  cin >> counter;
  if (counter < 1 || counter > 100)
    cout << "The number is not between 1 and 100." << endl;
  else
    cout << "The number is between 1 and 100." << endl;

  return 0;
}
```