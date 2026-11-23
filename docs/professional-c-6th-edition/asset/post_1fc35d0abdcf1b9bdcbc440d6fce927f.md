
When the compiler attempts to instantiate a template with types that do not support all the operations used by class template member functions that are called, the code will not compile, and the error messages will often be quite obscure. However, even if the types you want to use don't support the operations required by all the member functions of the class template, you can exploit selective instantiation to use some member functions but not others.

You can use concepts to write requirements for template parameters that the compiler can interpret and validate. The compiler can generate more readable errors if the template arguments passed to instantiate a template do not satisfy these requirements. Concepts are discussed later in this chapter.

## Distributing Template Code Between Files

With class templates, both the class template definition and the member function definitions must be available to the compiler from any source file that uses them. There are several mechanisms to accomplish this.

## Member Function Definitions in Same File as Class Template Definition

You can place the member function definitions directly in the module interface file where you define the class template itself. When you import this module in another source file where you use the template, the compiler will have access to all the code it needs. This mechanism is used for the previous Grid implementation.

## Member Function Definitions in Separate File

Alternatively, you can place the class template member function definitions in a separate module interface partition file. You then also need to put the class template definition in its own module interface partition. For example, the primary module interface file for the Grid class template could look like this:

```
export module grid;

export import :definition;
export import :implementation;
```

This imports and exports two module interface partitions: definition and implementation. The class template definition is defined in the definition partition:

```
export module grid:definition;

import std;

export template <typename T> class Grid { ... };
```

The implementations of the member functions are in the implementation partition, which also needs to import the definition partition because it needs the Grid class template definition:

```
export module grid:implementation;

import :definition;

import std;
```

```
export template <typename T>
Grid<T>::Grid(std::size_t width, std::size_t height)
    : m_width { width }, m_height { height }
{ /* ... */ }
// Remainder omitted for brevity.
```

## Template Parameters

In the Grid example, the Grid class template has one _template parameter_: the type that is stored in the grid. When you write the class template, you specify the parameter list inside the angle brackets, like this:

```
template <typename T>
```

This parameter list is similar to the parameter list of functions. As with functions, you can write a class template with as many template parameters as you want. Additionally, these parameters don't have to be types, and they can have default values.

## Non-type Template Parameters

Non-type template parameters are “normal” parameters such as ints and pointers—the kind of parameters which you’re familiar with from functions. However, non-type template parameters can only be integral types (char, int, long, and so on), enumerations, pointers, references, std::nullptr_t, auto, std::auto_t*, floating-point types, and class types. The latter, however, come with a lot of limitations, not further discussed in this text. Remember that templates are instantiated at compile time; hence, arguments for non-type template parameters are evaluated at compile time. That means such arguments must be literals or compile-time constants.

In the Grid class template, you could use non-type template parameters to specify the height and width of the grid instead of specifying them in the constructor. The principal advantage of using non-type template parameters instead of constructor parameters is that the values are known before the code is compiled. Recall that the compiler generates code for template instantiations by substituting the template parameters before compiling. Thus, you can use a normal two-dimensional array in the following implementation instead of a linearized representation using a vector that is dynamically resized. Here is the new class template definition with the changes highlighted:

```
export template <typename T, std::size_t WIDTH, std::size_t HEIGHT>
class Grid
{
public:
    Grid() = default;
    virtual ~Grid() = default;

    // Explicitly default a copy constructor and copy assignment operator.
    Grid(const Grid& src) = default;
    Grid& operator=(const Grid& rhs) = default;

    // Explicitly default a move constructor and move assignment operator.
    Grid(Grid&& src) = default;
    Grid& operator=(Grid&& rhs) = default;

    std::optional<T>& at(std::size_t x, std::size_t y);
```

```
const std::optional<T>& at(std::size_t x, std::size_t y) const;

std::size_t getHeight() const { return HEIGHT; }
std::size_t getWidth() const { return WIDTH; }

private:
void verifyCoordinate(std::size_t x, std::size_t y) const;

std::optional<T> m_cells[WIDTH][HEIGHT];
};
```

The template parameter list now has three parameters: the type of objects stored in the grid, and the width and height of the grid. The width and height are used to create a two-dimensional array to store the objects. Here are the class template member function definitions:

```
template <typename T, std::size_t WIDTH, std::size_t HEIGHT>
void Grid<T, WIDTH, HEIGHT>::verifyCoordinate(std::size_t x, std::size_t y) const
{
    if (x >= WIDTH) {
        throw std::out_of_range(std::format("{} ({}) must be less than width ({}).", x, WIDTH));
    }
    if (y >= HEIGHT) {
        throw std::out_of_range(std::format("{} ({}) must be less than height ({}).", y, HEIGHT));
    }
}
```

```
template <typename T, std::size_t WIDTH, std::size_t HEIGHT>
const std::optional<T>& Grid<T, WIDTH, HEIGHT>::at(
std::size_t x, std::size_t y) const
{
    verifyCoordinate(x, y);
    return m_cells[x][y];
}
```

```
template <typename T, std::size_t WIDTH, std::size_t HEIGHT>
std::optional<T>& Grid<T, WIDTH, HEIGHT>::at(std::size_t x, std::size_t y)
{
    return const_cast<std::optional<T>&>(std::as_const(*this).at(x, y));
}
```

Note that wherever you previously specified Grid<T> you must now specify Grid<T, WIDTH, HEIGHT> to specify the three template parameters.

You can instantiate this template and use it as follows:

```
Grid<int, 10, 10> myGrid;
Grid<int, 10, 10> anotherGrid;
myGrid.at(2, 3) == 42;
anotherGrid = myGrid;
println("{}", anotherGrid.at(2, 3).value_or(0));
```

This code seems great, but unfortunately, there are more restrictions than you might initially expect. First, you can't use a non-constant integer to specify the height or width. The following code doesn't compile:

```
size_t height = { 10 };
Grid<int, 10, height> testGrid; // DOES NOT COMPILE
```

If you define height as a constant, it compiles:

```
const size_t height = { 10 };
Grid<int, 10, height> testGrid; // Compiles and works
```

constexpr functions with the correct return type also work. For example, if you have a constexpr function returning a size_t, you can use it to initialize the height template parameter:

```
constexpr size_t getHeight() { return 10; }
Grid<double, 2, getHeight()> myDoubleGrid;
```

A second restriction might be more significant. Now that the width and height are template parameters, they are part of the type of each grid. That means Grid<int, 10, 10> and Grid<int, 10, 11> are two different types. You can't assign an object of one type to an object of the other, and variables of one type can't be passed to functions that expect variables of another type.

> NOTE Non-type template parameters become part of the type specification of instantiated objects.

## Default Values for Template Parameters

If you continue the approach of making height and width template parameters, you might want to provide defaults for the height and width non-type template parameters just as you did previously in the constructor of the Grid<> class template. C++ allows you to provide defaults for template parameters with a similar syntax. While you are at it, you could also provide a default for the T type parameter. Here is the class definition:

```
export template <typename T = int, std::size_t WIDTH = 10, std::size_t HEIGHT = 10>
class Grid
{
} // Remainder is identical to the previous version
```

You don't specify the default values for T, WIDTH, and HEIGHT in the template header for the member function definitions. For example, here is the implementation of at():

```
template <typename T, std::size_t WIDTH, std::size_t HEIGHT>
const std::optional<T>& Grid<T, WIDTH, HEIGHT>::at(
std::size_t x, std::size_t y) const
{
    verifyCoordinate(x, y);
    return m_cells[x][y];
}
```
