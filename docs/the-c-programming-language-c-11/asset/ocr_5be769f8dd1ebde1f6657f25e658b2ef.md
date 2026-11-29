```
Array shift(Array a, Point p)
{
    for (int i=0; i!=a.size(); ++i) {
        a[i].x += p.x;
        a[i].y += p.y;
    }
    return a;
}

Array ax = shift(points,{10,20});
```

The main advantages of **std::array** over a built-in array are that it is a proper object type (has assignment, etc.) and does not implicitly convert to a pointer to an individual element:

```
ostream& operator<<(ostream& os, Point p)
{
    cout << '{' << p[i].x << ',' << p[i].y << ' }';
}
```

```
void print(Point a[],int s) // must specify number of elements
{
    for (int i=0; i!=s; ++i)
        cout << a[i] << "\n";
}
```

```
template<typename T, int N>
void print(array<T,N>& a)
{
    for (int i=0; i!=a.size(); ++i)
        cout << a[i] << "\n";
}

Point point1[] = {{1,2},{3,4},{5,6}]; // 3 elements
array<Point,3> point2 = {1,2},{3,4},{5,6}; // 3 elements

void f()
{
    print(point1,4); // 4 is a bad error
    print(point2);
}
```

The disadvantage of **std::array** compared to a built-in array is that we can’t deduce the number of elements from the length of the initializer:

```
Point point1[] = {{1,2},{3,4},{5,6}}; // 3 elements
array<Point,3> point2 = {1,2},{3,4},{5,6}; // 3 elements
array<Point> point3 = {1,2},{3,4},{5,6}; // error: number of elements not given
```