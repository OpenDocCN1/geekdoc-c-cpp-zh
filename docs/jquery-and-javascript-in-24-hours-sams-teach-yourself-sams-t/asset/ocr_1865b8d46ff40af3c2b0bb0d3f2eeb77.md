```
```cpp
15:     lowerLeft.setX(left);
16:     lowerLeft.setY(bottom);
17: 
18:     lowerRight.setX(right);
19:     lowerRight.setY(bottom);
20: }
21: 
22: void Rectangle::setUpperLeft(Point location)
23: {
24:     upperleft = location;
25:     upperRight.setY(location.getY());
26:     upperleft.setX(location.getX());
27:     top = location.getY();
28:     left = location.getX();
29: }
30: 
31: void Rectangle::setLowerLeft(Point location)
32: {
33:     lowerLeft = location;
34:     lowerRight.setY(location.getY());
35:     upperleft.setX(location.getX());
36:     bottom = location.getY();
37:     left = location.getX();
38: }
39: 
40: void Rectangle::setLowerRight(Point location)
41: {
42:     lowerRight = location;
43:     lowerRight.setY(location.getY());
44:     lowerRight.setX(location.getX());
45:     bottom = location.getY();
46:     right = location.getX();
47: }
48: 
49: void Rectangle::setUpperRight(Point location)
50: {
51:     upperRight = location;
52:     upperLeft.setY(location.getY());
53:     upperRight.setX(location.getX());
54:     top = location.getY();
55:     right = location.getX();
56: }
57: 
58: void Rectangle::setTop(int newTop)
59: {
60:     top = newTop;
61:     upperLeft.setY(top);
```
```