in the list. This construct is not allowed in C++. This difficulty is best represented by an example.

In the following example, the function addIntegers has three parameters. In the prototype declaration, the second and third parameters have default values as shown. Actual parameter lists are provided for the four calls to the function. The first call defaults to parameter values, providing all three actual parameters. The second and third calls provide actual parameters for the first and second, but it defaults the third parameter. The fourth call defaults both the second and third parameters. Observe that in the C++ language, we cannot default only the second parameter while providing an actual parameter for the third.

```
#include <iostream>
using namespace std;

int addIntegers (int, int = 2, int = 6);
int main ( ) {
   int a = 13, b = 17, c = 19;
   cout << addIntegers (a, b, c) << endl;
   cout << addIntegers (a, b) << endl;
   cout << addIntegers (a, c) << endl;
   cout << addIntegers (a) << endl;
   return 0;
}
int addIntegers (int x, int y, int z) {
   return x + y + z;
}
```

The outputs from the program execution are as follows:

+   49
+   36
+   38
+   21