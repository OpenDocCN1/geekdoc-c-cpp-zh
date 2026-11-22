```
cin >> length >> breadth;
rect_area = area(length, breadth);
cout << "Area of Rectangle = " << rect_area << endl;
return 0;
}
float area(int r)
{
    return 3.14 * r * r;
}
float area(int l, int b)
{
    return l * b;
}
}
```

Input-Output:
Enter radius
5
Area of Circle = 78.5
Enter length and breadth
5 6
Area of Rectangle = 30

# Explanation

Program 7.16 contains two functions with the same name area. The function area() with one argument of int type is to find the area of a circle. The argument represents the radius of the circle. Another function with two arguments of int type is to find the area of a rectangle. The arguments represent the length and the breadth of the rectangle.

The function call area(radius); invokes the area() with one argument and finds the area of the circle and returns it to the calling program. The function call area(length, breadth); invokes the area() with two arguments and finds the area of the rectangle and returns it to the calling program.

In both the example programs, the selection of a function by the compiler for execution was straightforward because of the exact match between the actual arguments and the formal arguments of a function. There may arise some situations where there may not be exact match. In such cases, the function calls are resolved subject to the following guidelines:

+   1. The compiler uses default promotions like from char to int
+   2. When no match is found even after checking for default promotions, the compiler then uses the built-in conversions (from the formal arguments to the actual arguments) like int to float or float to int to find a unique match.
+   3. When both of them fail, the compiler uses the user-defined conversions (if any) in combination with the default promotions and the built-in conversions to find a unique match.

The rules are not necessarily mutually exclusive. If there is possibility of multiple matches, the compiler will generate an appropriate error message.

Consider the following example:

```
int sum(int);
float sum(float);
cout << sum(7);
```