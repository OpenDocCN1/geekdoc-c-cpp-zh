```
26: upperRight.setY(location.getY());
27: lowerLeft.setX(location.getX());
28: top = location.getY();
29: left = location.getX();
30: }
31:
32: void Rectangle::setLowerLeft(Point location)
33: {
34: lowerLeft = location;
35: upperRight.setY(location.getY());
36: upperLeft.setX(location.getX());
37: bottom = location.getY();
38: left = location.getX();
39: }
40:
41: void Rectangle::setLowerRight(Point location)
42: {
43: lowerRight = location;
44: lowerLeft.setY(location.getY());
45: upperRight.setX(location.getX());
46: bottom = location.getY();
47: right = location.getX();
48: }
49:
50: void Rectangle::setUpperRight(Point location)
51: {
52: upperRight = location;
53: upperLeft.setY(location.getY());
54: lowerRight.setX(location.getX());
55: top = location.getY();
56: right = location.getX();
57: }
58:
59: void Rectangle::setTop(int newTop)
60: {
61: top = newTop;
62: upperLeft.setY(top);
63: upperRight.setY(top);
64: }
65:
66: void Rectangle::setLeft(int newLeft)
67: {
68: left = newLeft;
69: upperLeft.setX(left);
70: lowerLeft.setX(left);
71: }
72:
73: void Rectangle::setBottom(int newBottom)
74: {
75: bottom = newBottom;
76: lowerLeft.setY(bottom);
77: lowerRight.setY(bottom);
78: }
79:
80: void Rectangle::setRight(int newRight)
81: {
82: right = newRight;
83: upperRight.setX(right);
```