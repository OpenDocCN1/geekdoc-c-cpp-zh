```
```cpp
Point GetThePoint() {
    return {.y = 3, .z = 4};
}
```
```

Another application is pushing elements to a std::vector or another STL container.

```
```cpp
auto GetVectorOfPoints()
{
    std::vector<Point> points();

    // Create a Point in-place of a container
    points.emplace_back(Point{.y = 5, .z = 6});

    return points;
}
```
```

The pattern in A is the same as for the return statement. Thanks to designated initializers, we can create the object with only a subset of its members initialized directly in an emplace_back call.

One additional advantage is readability. By explicitly naming the members and their values, code can become more readable and less error-prone.

# ## 8.2.5 Named arguments in C++: Aggregates with designated initializers

The advantage we saw before with const that we can create and initialize an aggregate thanks to designated initializers with a single statement has more advantages. Before, I only talked about making the object const, but there are more places where creating an object in a single statement is beneficial.

Consider the following function FileAccess, which opens a file either for writing or only for reading and can close it:

```
```cpp
void FileAccess(bool open, bool close, bool readonly);

void Use()
```
```