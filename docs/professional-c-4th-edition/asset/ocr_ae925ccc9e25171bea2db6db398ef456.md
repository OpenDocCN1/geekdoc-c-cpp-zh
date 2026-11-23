# # Non-type Template Parameters

Non-type parameters are “normal” parameters such as ints and pointers: the kind of parameters with which you’re familiar from functions and methods. However, non-type template parameters can only be integral types (char, int, long, and so on), enumeration types, pointers, references, and std::nullptr_t. Starting with C++17, you can also specify auto, auto*, auto&, and so on, as the type of a non-type template parameter. In that case, the compiler deduces the type automatically.

In the grid class template, you could use non-type template parameters to specify the height and width of the grid instead of specifying them in the constructor. The principle advantage to specifying non-type parameters in the template list instead of in the constructor is that the values are known before the code is compiled. Recall that the compiler generates code for templatized methods by substituting the template parameters before compiling. Thus, you can use a normal two-dimensional array in your implementation instead of a vector of vectors that is dynamically resized. Here is the new class definition:

```
```cpp
template <typename T, size_t WIDTH, size_t HEIGHT>
class Grid
{
    public:
    Grid() = default;
    virtual ~Grid() = default;

    // Explicitly default a copy constructor and assignment operator.
    Grid(const Grid& rhs) = default;
    Grid& operator=(const Grid& rhs) = default;

    std::optional<T&> at(size_t x, size_t y);
    const std::optional<T&> at(size_t x, size_t y) const;

    size_t getHeight() const { return HEIGHT; }
    size_t getWidth() const { return WIDTH; }

    private:
    void verifyCoordinate(size_t x, size_t y) const;

    std::optional<T> mCells[WIDTH][HEIGHT];
};
```
```

This class does not explicitly default the move constructor and move assignment operator, because C-style arrays do not support move semantics anyways.

Note that the template parameter list requires three parameters: the type of objects stored in the grid, and the width and height of the grid. The width and height are used to create a two-dimensional array to store the objects. Here are the class method definitions:

```
```cpp
template <typename T, size_t WIDTH, size_t HEIGHT>
void Grid<T, WIDTH, HEIGHT>::verifyCoordinate(size_t x, size_t y) const
{
    if (x >> WIDTH || y >> HEIGHT) {
```
```