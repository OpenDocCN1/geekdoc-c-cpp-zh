```
// while Loop Example 5

// Prompt the user to specify how many double values they
// would like to enter, then get that number of values
// and add them together to form their sum.

#include <iostream>

int main() {
    int numValuesEnteredSoFar=0;
    int numValuesToEnter;
    double numEntered, sum;

    cout << "while Loop Example 5" << endl << endl;

    cout << "How many numbers would you like to enter? ";
    cin >> numValuesToEnter;

    sum = 0.0; // initializing accumulated sum

    // start the loop...
    while (numValuesEnteredSoFar < numValuesToEnter) {
        numValuesEnteredSoFar++; // keep track of the values entered

        // prompt user for each value and include which
        // number it is in the prompt
        cout << "Enter value " << numValuesEnteredSoFar << ": ";
        cin >> numEntered;

        sum = sum + numEntered;
    }

    cout << "The sum of the values entered was "
         << sum << endl;

    return 0;
}
```