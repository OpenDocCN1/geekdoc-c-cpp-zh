throughout the project. When const has finally been added to all the correct places, you can say that your classes are **const correct**.

# ## 2.14 Subobjects

An object can contain another object, in which case the contained object is considered to be a **subobject**. In Example 2.22, each `Square` has two `Point` subobjects.

```
EXAMPLE 2.22 src/subobject/subobject.h

[ . . . ]
class Point {
public:
Point(int xx, int yy) : m_x(xx), m_y(yy) {}
~Point() {
cout << "Point destroyed: ("
<< m_x << ", " << m_y << ")" << endl;
}
private:
int m_x, m_y;
};

class Square {
public:
Square(int ulx, int uly, int lrx, int lry)
: m_UpperLeft(ulx, uly), m_LowerRight(lrx, lry) 1
{}

Square(const Point& ul, const Point& lr) :
m_UpperLeft(ul), m_LowerRight(lr) 2
private:
Point m_UpperLeft, m_LowerRight; 3
};

[ . . . ]
```

+   1 Member initialization is required here because there is no default ctor.
+   2 Initialize members using the implicitly generated Point copy ctor.
+   3 Embedded subobjects.