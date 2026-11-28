duplicating similar code in two overloaded functions. When code is duplicated to perform the same task, a change you make later to one function could be overlooked in the other, introducing errors to your program.

The main function on lines 40–48 creates a Rectangle object and calls drawShape() twice, first with no parameters and then with two integers.

The compiler decides which function to call based on the number and type of parameters entered. A potential third overloaded function named drawShape() could take one dimension and use it for both width and height.

# # Using Default Values

Just as ordinary functions can have one or more default values, so can each function of a class. The same rules apply for declaring the default values, as illustrated by the Rectangle2 program in Listing 14.2.

# **LISTING 14.2** The Full Text of Rectangle2.cpp

```
1: #include <iostream>
2:
3: class Rectangle
4: {
5: public:
6:     Rectangle(int width, int height);
7:     ~Rectangle(){}
8:     void drawShape(int aWidth, int aHeight,
9:         bool useCurrentValue = false) const;
10: private:
11:     int width;
12:     int height;
13: };
14:
15: Rectangle::Rectangle(int aWidth, int aHeight)
16: {
17:     width = aWidth;
18:     height = aHeight;
19: }
20: void Rectangle::drawShape(
21:     int aWidth,
22:     int aHeight,
23:     bool useCurrentValue
24:     const
25: )
26: {
27:     int printWidth;
28:     int printHeight;
29:     if (useCurrentValue == true)
30:     {
31:         printWidth = width;
32:         printHeight = height;
33:     }
```