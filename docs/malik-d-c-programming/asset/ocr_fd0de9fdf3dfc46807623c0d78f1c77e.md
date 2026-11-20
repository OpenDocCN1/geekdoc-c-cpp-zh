unused columns to the left are filled with spaces. The output stream variables can use the manipulator `setfill` to fill the unused columns with a character other than a space.

The syntax to use the manipulator `setfill` is:

```
ostreamVar << setfill(ch);
```

where `ostreamVar` is an output stream variable and `ch` is a character. For example, the statement:

```
cout << setfill('*');
```

sets the fill character to `'*'` on the standard output device.

To use the manipulator `setfill`, the program must include the header file `iomanip`.

The program in Example 3-13 illustrates the effect of using `setfill` in a program.

# EXAMPLE 3-13

```
//Example: This program illustrates how the function
//setfill works.

#include <iostream>
#include <string>
#include <iomanip> //Line 3

using namespace std; //Line 4

int main()
{
    string name = "Jessica"; //Line 6
    double gpa = 3.75; //Line 7
    int scholarship = 7850; //Line 9

    cout << "123456789012345678901234567890" << endl; //Line 10
    cout << fixed << showpoint << setprecision(2); //Line 11

    cout << setw(10) << name << setw(7) << gpa
         << setw(8) << scholarship << endl; //Line 12

    cout << setfill('*'); //Line 13
    cout << setw(10) << name << setw(7) << gpa
         << setw(8) << scholarship << endl; //Line 14

    cout << setw(10) << name << setfill('*')
         << setw(7) << gpa
         << setw(8) << scholarship << endl; //Line 15
}
```