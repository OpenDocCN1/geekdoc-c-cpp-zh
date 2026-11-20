Suppose you have the following statements:

```
int a, b;
char ch;
double d;
```

The following function calls are legal:

+   1. funcExp(a, b, d);
+   2. funcExp(a, 15, 34.6, 'B', 87, ch);
+   3. funcExp(b, a, 14.56, 'D');

In statement 1, the default values of w, x, y, and z are used. In statement 2, the default value of w is replaced by 'B', the default value of x is replaced by 87, the default value of y is replaced by the value of ch, and the default value of z is used. In statement 3, the default value of w is replaced by 'D', and the default values of x, y, and z are used.

The following function calls are illegal:

+   1. funcExp(a, 15, 34.6, 46.7);
+   2. funcExp(b, 25, 48.76, 'D', 4567, 78.34);

In statement 1, because the value of w is omitted, all other default values must be omitted. In statement 2, because the value of y is omitted, the value of z should be omitted, too.

The following are illegal function prototypes with default parameters:

+   1. void funcOne(int x, double z = 23.45, char ch, int u = 45);
+   2. int funcTwo(int length = 1, int width, int height = 1);
+   3. void funcThree(int x, int& y = 16, double z = 34);

In statement 1, because the second parameter z is a default parameter, all other parameters after z must also be default parameters. In statement 2, because the first parameter is a default parameter, all parameters must be default parameters. In statement 3, a constant value cannot be assigned to y because y is a reference parameter.

Example 6-19 further illustrates functions with default parameters.

# EXAMPLE 6-19

```
#include <iostream>
#include <iomanip>
using namespace std;
int volume(int l = 1, int w = 1, int h = 1);
void funcOne(int& x, double y = 12.34, char z = 'B');
```