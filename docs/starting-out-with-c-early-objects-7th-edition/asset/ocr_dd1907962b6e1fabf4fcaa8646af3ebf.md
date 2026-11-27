```
// This program illustrates what can happen when a
// float point number is entered for an integer variable.
#include <iostream>
using namespace std;

int main()
{
    int intNumber;
    double floatNumber;

    cout << "Input a number: ";
    cin >> intNumber;
    cout << "Input a second number: ";
    cin >> floatNumber;
    cout << "You entered " << intNumber << " and " << floatNumber << endl;
    return 0;
}
```

```
Program Output with Example Input Shown in Bold
Enter a number: 12.3[Enter]
Input a second number:
You entered 12 and .3
```

Let's look more closely at what occurred in Program 3-2. When prompted for the first number, the user entered 12.3 from the keyboard. However, because cin was reading a value into intNumber, an integer variable, it stopped reading when it got to the decimal point and a 12 was stored in intNumber. When the second cin statement needed a value to read into floatNumber, it had left in the input buffer, the .3 left over from the user's first input. Instead of waiting for the user to enter a second number, the .3 was read in and stored in floatNumber.

Later you will learn how to prevent something like this from happening, but for now this illustrates the need to provide the user with clear prompts. If the user had been specifically prompted to enter an integer for the first number, there would have been less chance of a problem