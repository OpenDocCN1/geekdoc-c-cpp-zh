
The following input value, which includes a decimal point, was also entered correctly.

```
Enter a numeric value, followed by <Enter> 123.456
Your input value is 123.456
Program terminating.
```

The following input value is Control-Z at a PC keyboard. Keyboard input is terminated, but we shall see later that keyboard input can be resumed following a usage of the call cin.clear().

```
Enter a numeric value, followed by <Enter> ^Z
Program terminating.
```

The following input value erroneously contains all alphabetics. Notice that a display of one of the program's diagnostic messages was triggered.

```
Enter a numeric value, followed by <Enter> asd
Invalid input value.
Program terminating.
```

The following input value erroneously contains the letter e in the third position.

```
Enter a numeric value, followed by <Enter> 12e
Your input value is 12
Program terminating.
```

Note that the operator >> assumes that the numeric field input terminates following the digit 2 and before the letter e. The operator >> leaves the letter e as input to the next input field. This can have some serious side effects with regard to the integrity of our programmed data input procedure. This is one reason why we need to perform appropriate testing of data inputs.

## 4.4 Testing for the End-Of-Input Indicator Using Numeric Input

After issuing the command to run your program or after entering data into your program, the user may decide not to enter all of the data that the program expects. The proper way for the users to indicate that they do not wish to enter any further data into your program is to enter the EOF (End-Of-File) command into the current data field. On Windows systems, the EOF command is Control-Z, where the user holds down the Ctrl key while pressing the Z key in lowercase. On UNIX systems, the EOF command is Control-D, entered in the same way. The EOF command is a privileged command, which means that no further input will be entered into a program. This command must be attended to prior to any other command or condition. Also, if the users enter the EOF command, they can expect to exit the program as if no error condition had occurred. So in some situations, the program may terminate immediately, and in other situations, the program may produce summaries before terminating. However, no more user input is expected unless the user program invokes cin.clear(), which will start up program input again. (See section 4.6 below for more information about the usage of cin.clear().)

This means that the program should test cin.eof() prior to testing for cin.good(), because the test for cin.good() presumes that the data entered into the input field was not the EOF command. An example of this priority of testing is shown in the program that is contained in the previous subsection. On the other hand, if the program tests for cin.good() prior to testing for cin.eof(), the program will assume that the data value in the input field may be tested first for whether that value is valid. The result will be that the program will fail to terminate appropriately when the EOF indicator, i.e., Control-Z, is entered and will subsequently produce bogus outputs. Be aware that the term “bogus” has a special meaning in this context. A program input or output is considered to be bogus if we humans understand that it is incorrect, but the program processes the value as if it were appropriate. In addition, any program that accepts such values as valid is considered to be a bogus program.

The two tests of cin.eof() and cin.good() are system-level tests. They are testing whether system-level criteria of C++ usage are adhered to. Also, we have indicated above that they should be performed in the order shown. After the system-level tests have been made, the program can then make the application-level tests. For example, the program that is illustrated in the section above may also need to test whether the input value is not negative. Such a test would occur in the third position, as indicated in the enhanced program below.

```
#include <iostream>
using namespace std;
int main ( ) {
    double a;
    cout << "Enter a non-negative numeric value, "
         << "followed by <Enter> ";
    cin >> a;
    if ( !cin.eof() )
        if ( cin.good() )
            if ( !a<0 ) // third position
                cout << "Your input value is " << a << endl;
            else
                cout << " Input value out of range. " << endl;
        else
            cout << "Invalid input value."<< endl;
    cout << "Program terminating."<< endl;
    return 0;
}
```

If the value 3 is entered, the program produces the output

Your input value is 3

If the value 0 or the value -2 is entered, the program produces the output

Input value out of range.

## 4.5 Program to Input and Test Two Data Values from the User's Keyboard

As you may have surmised, in order to input and individually test two data values from the user's keyboard, the program has to contain additional code that inputs and tests the second value. However, the new code should not follow sequentially after the first block of code because that ordering would assume that the first block of code had done its job properly in all cases. In order to be thorough, the new code must be nested within the existing code, as shown below. This kind of code is valuable if the program has to direct a user to input new data for a single variable because it tests each individual value immediately as it is entered into the program run. However, you see that the code is highly redundant. We will find later that such code can be replaced by C++ function calls. (See Chapter 9, “Defining and Using Functions,” for more information on this topic.)

```
#include <iostream>
using namespace std;
int main ( ) {
double a, b;
cout << "Enter a numeric value, followed by <Enter> ";
cin >> a;
if (!cin.eof())
    if (cin.good())
    {
        cout << "Your input value is " << a << endl;
        // Code to input second value nested within code to input first
        cout << "Enter another numeric value, followed by <Enter> ";
        cin >> b;
        if (cin.eof())
            if (cin.good())
                cout << "Your input value is " << b << endl;
            else
                cout << "Invalid input value." << endl; }
        // End of code to input second value
    else
        cout << "Invalid input value." << endl;
cout << "Program terminating." << endl;
return 0;
}
```

In the following execution, the values 123 and 456 were entered properly into the program run.

```
Enter a numeric value, followed by <Enter> 123
Your input value is 123
Enter another numeric value, followed by <Enter> 456
Your input value is 456
Program terminating.
```

In the following execution, the value 12e was incorrectly entered for the first value. You will notice again that the value 12 was assigned to the first field. But this time, the e was tested for the second field and found to be invalid.

```
Enter a numeric value, followed by <Enter> 12e
Your input value is 12
Enter another numeric value, followed by <Enter>
Invalid input value.
Program terminating.
```

However, notice that the exponential, or power-of-ten, notation is acceptable for inputs to the double-precision fields.

```
Enter a numeric value, followed by <Enter> 123e+08
Your input value is 1.23e+010
Enter another numeric value, followed by <Enter> 123e-08
Your input value is 1.23e-006
Program terminating.
```

Notice that the internal data normalizing procedures for handling data in scientific notation changed the form of the input data to an internal form which has only one digit of significance to the left of the decimal point. This required the adjustment of the exponent (power of 10) to the right of the letter e in the output value.

## 4.6 Entering and Wholesale Testing Two Data Values from the User's Keyboard

There are programming contexts where the tedium of the previous section can be dispensed. Usually, those cases involve only a small number of input fields, and the user does not mind the ambiguity of blanket run-time error messages. In such a case, the program may contain a single cin >> statement, which inputs the complete list of variables, followed by a single occurrence of the testing for cin.eof() and cin.good(), as shown below. If you try to isolate the erroneous input value in the program run by using a cout << statement, you will notice that it is not immediately possible in this program, as shown in the illustrations below.

```
#include <iostream>
using namespace std;
int main ( )
{
double a, b;
cout << "Enter two numeric values, following each by <Enter> ";
```
