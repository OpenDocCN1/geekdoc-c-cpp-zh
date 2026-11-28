| Manipulator | Description |
| :--- | :--- |
| showbase | Show the base when printing numbers. |
| noshowbase | Do not show the base when printing numbers. |
| showpoint | Forces decimal point and trailing zeros to be displayed. |
| noshowpoint | Prints no trailing zeros and drops decimal point if possible. |
| showpos | Prints a + with nonnegative numbers. |
| noshowpos | Prints no + with nonnegative numbers. |

You have already encountered some of these manipulators in Chapter 3. The oct, dec, and hex manipulators can be used with both input and output streams; they allow numbers to be read or written using the octal, decimal, or hexadecimal number systems. Program 13-3 demonstrates how to use cin and cout to read and write decimal, hexadecimal, and octal values.

```
//This program demonstrates input and output of numbers
//using the octal, decimal, and hexadecimal number systems.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    int a, b;

    // Read two decimals and print hex and octal equivalents
    cout << "Enter two decimal numbers: ";
    cin >> a >> b;
    cout << "The numbers in decimal: " << a << '\t' << b << endl;
    cout << "The numbers in hexadecimal: " << hex
        << showbase << a << '\t' << b << endl;
    cout << "The numbers in octal: " << oct
        << a << '\t' << b << endl;

    // Read some hexadecimals and print their decimal equivalents
    cout << "Enter two hexadecimal numbers: ";
    cin >> hex >> a >> b;
    cout << "You entered decimal " << dec
        << a << '\t' << b << endl;

    // Read some octals and print their decimal equivalents
    cout << "Enter two octal numbers: ";
    cin >> oct >> a >> b;
    cout << "You entered decimal " << dec
        << a << '\t' << b << endl;

    return 0;
}
```