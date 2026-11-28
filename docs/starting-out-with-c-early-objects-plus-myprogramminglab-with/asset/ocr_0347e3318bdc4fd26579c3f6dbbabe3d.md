| If the User Enters . . . | The Program Will Display What Number (Stored in value3)? |
| :--- | :--- |
| 2 | |
| 5 | |
| 4.3 | |
| 6 | |

3.13 Complete the following program skeleton so it displays the volume of a cylindrical fuel tank. The formula for the volume of a cylinder is Volume = \(\pi r^2 h\) where \(\pi\) is 3.14159 \(r\) is the radius of the tank \(h\) is the height of the tank

```
#include <iostream>
#include <cmath>

int main()
{
    double volume, radius, height;
    cout << "This program will tell you the volume of\n";
    cout << " a cylinder-shaped fuel tank.\n";
    cout << "How tall is the tank? ";
    cin >> height;
    cout << "What is the radius of the tank? ";
    cin >> radius;

    // You must complete the program.
    return 0;
}
```

# 3.3 Data Type Conversion and Type Casting

CONCEPT: Sometimes it is necessary to convert a value from one data type to another. C++ provides ways to do this.

If a floating-point value is assigned to an int variable, what value will the variable receive? If an int is multiplied by a float, what data type will the result be? What if a double is divided by an unsigned int? Is there any way of predicting what will happen in these instances? The answer is yes. When an operator’s operands are of different data types, C++ automatically converts them to the same data type. When it does this it follows a set of rules, and understanding these rules will help you prevent subtle errors from creeping into your programs.