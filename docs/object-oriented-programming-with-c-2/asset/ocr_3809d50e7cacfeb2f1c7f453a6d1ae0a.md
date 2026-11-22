```
int r;
float area, circum;
cout << "Enter radius of a circle \\n";
cin >> r;
area = PI * r * r;
circum = 2 * PI * r;
cout << "Area = " << area << "\\n";
cout << "Circumference = " << circum << "\\n";
return 0;
```

The preprocessor acts on the source program and produces the following output. Note that the macro PI has been replaced by the value 3.14 by the preprocessor. The process of replacement of macros by their corresponding segments of text is termed as macros substitution. The output produced by the preprocessor is then submitted to the compiler for compilation.

```
#define PI 3.14
#include <iostream.h>
int main(void)
{
    int r;
    float area, circum;
    cout << "Enter radius of a circle \\n";
    cin >> r;
    area = 3.14 * r * r;
    circum = 2 * 3.14 * r;
    cout << " Area = " << area << "\\n";
    cout << "Circumference = " << circum << "\\n";
    return 0;
}
```

# Input-Output:

Enter radius of a circle
4
Area = 50.240002
Circumference = 25.120001

In Program 12.1, the segment of text happened to be a numeric value. In fact, it can be a string enclosed within double quotes or a C++ statement.

# EXAMPLE

```
#define ACCEPT cout << "Enter two numbers \\n"
```

Here, the macro ACCEPT is assigned a C++ statement cout << "Enter two numbers \\n".