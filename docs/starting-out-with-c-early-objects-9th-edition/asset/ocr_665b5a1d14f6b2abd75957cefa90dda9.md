# Contents of Rectangle.cpp

```
```cpp
1 // Rectangle.cpp is the Rectangle class function implementation file.
2 #include "Rectangle.h"
3
4 /**********************************************************************
5  *
6  * Rectangle::setLength
7  * If the argument passed to the setLength function is zero or
8  * greater, it is copied into the member variable length, and true
9  * is returned. If the argument is negative, the value of length
10 * remains unchanged and false is returned.
11 ************************************************************************/
12 bool Rectangle::setLength(double len)
13 {
14    bool validData = true;
15
16    if (len >= 0)      // If the len is valid
17       length = len;   // copy it to length
18    else
19       validData = false;   // else leave length unchanged
20
21    return validData;
22 }
23
24 /**********************************************************************
25  *
26  * Rectangle::setWidth
27  * If the argument passed to the setWidth function is zero or
28  * greater, it is copied into the member variable width, and true
29  * is returned. If the argument is negative, the value of width
30 * remains unchanged and false is returned.
31 ************************************************************************/
32 bool Rectangle::setWidth(double w)
33 {
34    bool validData = true;
35
36    if (w >= 0)     // If w is valid
37       width = w;   // copy it to width
38    else
39       validData = false; // else leave width unchanged
40
41    return validData;
42 }
43
44 /**********************************************************************
45  *
46  * Rectangle::getLength
47  * This function returns the value in member variable length.
48 ************************************************************************/
49 double Rectangle::getLength()
50 {
51    return length;
52 }
```
```