# # Default Values for Type Parameters

If you continue the approach of making height and width template parameters, you might want to provide defaults for the height and width non-type template parameters just as you did previously in the constructor of the `Grid<>` class. C++ allows you to provide defaults for template parameters with a similar syntax. While you are at it, you could also provide a default for the `T` type parameter. Here is the class definition:

```
```cpp
template <typename T = int, size_t WIDTH = 10, size_t HEIGHT = 10>
class Grid
{
};
// Remainder is identical to the previous version
```
```

You need not specify the default values for `T`, `WIDTH`, and `HEIGHT` in the template specification for the method definitions. For example, here is the implementation of `at()`:

```
```cpp
template <typename T, size_t WIDTH, size_t HEIGHT>
const std::optional<T>& Grid<T, WIDTH, HEIGHT>::at(size_t x, size_t y) const
{
    verifyCoordinate(x, y, y);
    return mCells[x][y];
}
```
```

Now, you can instantiate a `Grid` without any template parameters, with only the element type, the element type and the width, or the element type, width, and height:

```
```cpp
Grid<> myIntGrid;
Grid<int> myGrid;
Grid<int, 5> anotherGrid;
Grid<int, 5, 5> aFourthGrid;
```
```

Note that if you don't specify any class template parameters, you still need to specify an empty set of angle brackets. For example, the following does not compile!

```
```cpp
Grid myIntGrid;
```
```

The rules for default arguments in class template parameter lists are the same as for functions or methods; that is, you can provide defaults for parameters in order starting from the right.

# # Template Parameter Deduction for Constructors

C++17 adds support to automatically deduce the template parameters from the arguments passed to a class template constructor. Before C++17, you always had to specify all the template parameters for a class template explicitly.

For example, the Standard Library has a class template called `std::pair`, defined in `<utility>`, and discussed in Chapter 17 in detail. For now, it suffices to know that a `pair` stores exactly two values of two possibly different types, which you have to specify as the template parameters:

```
```cpp
std::pair<int, double> pair1(1, 2.3);
```
```

To avoid the need of having to write the template parameters, a helper function template called `std::make_pair()` is available. Details of function templates are discussed later in this chapter. Function templates have always supported the automatic deduction of template parameters based on