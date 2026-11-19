pass a GeometricObject
pass a Circle
pass a Rectangle

```
14 {
15     displayGeometricObject(&GeometricObject());
16     displayGeometricObject(&Circle(5));
17     displayGeometricObject(&Rectangle(4, 6));
18
19     return 0;
20 }
```

![](bbox=[0.2, 0.2, 0.9, 0.27])

However, if the object argument is passed by value, the virtual functions are not bound dynamically. As shown in Listing 15.11, even though the function is defined to be virtual, the output is the same as it would be without using the virtual function.

# LISTING 15.11 VirtualFunctionDemoPassByValue.cpp

```
1 #include <iostream>
2 #include "GeometricObject.h"
3 #include "DerivedCircle.h"
4 #include "DerivedRectangle.h"
5
6 using namespace std;
7
8 void displayGeometricObject(GeometricObject g)
9 {
10    cout << g.toString() << endl;
11 }
12
13 int main()
14 {
15    displayGeometricObject(GeometricObject());
16    displayGeometricObject(Circle(5));
17    displayGeometricObject(Rectangle(4, 6));
18
19    return 0;
20 }
```

![](bbox=[0.2, 0.69, 0.9, 0.76])

virtual

Note the following points regarding virtual functions:

+   If a function is defined virtual in a base class, it is automatically virtual in all its derived classes. The keyword virtual need not be added in the function declaration in the derived class.

+   Matching a function signature and binding a function implementation are two separate issues. The declared type of the variable decides which function to match at compile time. This is static binding. The compiler finds a matching function according to parameter type, static number of parameters, and order of the parameters at compile time. A virtual function may be implemented in several derived classes. C++ dynamically