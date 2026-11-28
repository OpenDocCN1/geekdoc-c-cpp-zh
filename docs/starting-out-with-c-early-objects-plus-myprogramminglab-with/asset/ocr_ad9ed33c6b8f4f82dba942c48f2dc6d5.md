```
```cpp
{ diameter = right.diameter;
centerX = right.centerX;
centerY = right.centerY; }
... Other member functions follow ...
};
```
```

```
```cpp
C) class Point
{
private:
int xCoord;
int yCoord;
public:
Point (int x, int y)
{ xCoord = x; yCoord = y; }
// Overloaded + operator
void operator+(const &Point Right)
{ xCoord += right.XCoord;
yCoord += right.yCoord;
}
... Other member functions follow ...
};
```
```

```
```cpp
D) class Box
{
private:
double width;
double length;
double height;
public:
Box(double w = 1, l, h)
{ width = w; length = l; height = h; }
// Overloaded prefix ++ operator
void operator++()
{ ++width; ++length; }
// Overloaded postfix ++ operator
void operator++()
{width++; length++; }
... Other member functions follow ...
};
```
```

```
```cpp
E) class Yard
{
private:
double length;
public:
Yard(double l)
{ length = l; }
// double conversion function
void operator double()
{ return length; }
... Other member functions follow ...
};
```
```