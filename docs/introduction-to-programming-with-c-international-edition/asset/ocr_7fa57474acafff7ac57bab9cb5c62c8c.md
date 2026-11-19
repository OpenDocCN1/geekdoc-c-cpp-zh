```
```cpp
58     throw TriangleException(side1, side2, side3);
59
60     this->side2 = side2;
61 }
62
63 void setSide3(double side3)
64 {
65     check(side3);
66
67     if (!isValid(side1, side2, side3))
68         throw TriangleException(side1, side2, side3);
69
70     this->side3 = side3;
71 }
72
73 double getPerimeter() const
74 {
75     return side1 + side2 + side3;
76 }
77
78 double getArea() const
79 {
80     double s = getPerimeter() / 2;
81     return sqrt(s * (s - side1) * (s - side2) * (s - side3));
82 }
83
84 private:
85     double side1, side2, side3;
86
87     bool isValid(double side1, double side2, double side3) const
88     {
89         return (side1 < side2 + side3) && (side2 < side1 + side3) &&
90             (side3 < side1 + side2);
91     }
92
93     void check(double side) const
94     {
95         if (side <= 0)
96             throw NonPositiveSideException(side);
97     }
98 }
99 #endif
```
```

The new `Triangle` class is identical to the one in Listing 16.10, except that it also checks nonpositive sides. When a `Triangle` object is created, all of its sides are checked by invoking the `check` function (lines 18–20). The `check` function checks whether a side is nonnegative (line 94); it throws a `NonPositiveSideException` (line 95).

Listing 16.14 gives a test program that prompts the user to enter three sides (lines 9–11) and creates a `Triangle` object (line 12).

# Listing 16.14 MultipleCatchDemo.cpp

```
```cpp
1 #include <iostream>
2 #include "NewTriangle.h"
3 using namespace std;
4
5 int main()
6 {
7   try
```
```