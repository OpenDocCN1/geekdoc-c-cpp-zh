Given a curve 'ec' defined along some equation in a finite field (such as 'ec': y^2 = x^3 + ax + b) point multiplication is defined as the repeated addition of a point along that curve.

wiki link http://en.wikipedia.org/wiki/Elliptic_curve_point_multiplication

point multiply

```
```cpp
/*
Point scalarMultiply(int k, const Point& a)
{
    Point acc = a;
    Point res = Point(0,0,*ellipticCurve);
    int i = 0, j = 0;
    int b = k;
    while(b)
    {
        if (b & 1)
        {
            addDouble(i-j,acc); //bit is
            set; acc = 2^(i-j)*acc
            res += acc;
        }
        j = i; //last bit set
    }
    b >>= 1;
    ++i;
    cout << res.getX() << "\t" << res.
    getY() << endl;
}
return res;
}
```
```

//doubling step for point multiplication

```
```cpp
void addDouble(int multiplier, Point& point)
{
    if (multiplier > 0)
    {
        Point tempPoint = point;
        for (int i = 0; i < multiplier; i++)
        {
            tempPoint += tempPoint;// repeated addition
        }
        point = tempPoint;
    }
}
```
```