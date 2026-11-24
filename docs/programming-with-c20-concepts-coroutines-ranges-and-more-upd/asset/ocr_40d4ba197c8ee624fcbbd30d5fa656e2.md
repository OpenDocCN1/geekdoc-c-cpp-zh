```
FileAccess(.open = true, .close = false, .readonly = true);
```

The code becomes clear. No unnecessary comments in the code, which may be wrong. Using an aggregate as a function parameter together with designated initializers can be seen as the poor man's solution to named arguments in C++.

An aggregate with designated initializers can be a nice way to model optional arguments for a function. With default parameters, we always have to fill them from left to right, regardless of whether we like to set the first argument. We can omit members of an aggregate, as we have seen. This increases flexibility in such cases.

For a large number of parameters, I think aggregates with designated initializers are a good option. However, I would also like to point out here that using strong types instead of bools all over the place can increase your code's robustness even more.

# 8.2.6 Overload resolution and designated initializers

Another element C++ has that C doesn't is overload resolution. This happens if we have a function that takes an aggregate, and we decide to use curly braces only and do not name the type explicitly. Here is an example that illustrates this situation:

```
struct Point2D {
  int X;  // Note that this is a capital X
  int y;
};

// Two functions which overload
void Add(const Point& p, int v);
void Add(const Point2D& p, int v);

void Use()
{
  Add({.X = 3, .y = 4}, 3);  // Fine, selects Point2D
  Add({.y = 4, .x = 3}, 3);  // Fine, selects Point

  // Will not compile as soley .y is ambiguous
  // Add({.y = 4}, 3);
}
```