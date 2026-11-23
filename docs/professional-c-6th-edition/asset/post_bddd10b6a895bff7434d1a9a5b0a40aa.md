
To query whether an optional contains an actual value, you use the `has_value()` member function, while `value()` is used to retrieve this value.

This function template works on any `Grid`, as long as there is an addition operator for the type of elements stored in the grid. The only problem with this implementation is that it accesses private members `m_width` and `m_height` of the `Grid` class. The obvious solution is to use the public `getWidth()` and `getHeight()` member functions, but let's see how you can make a function template a friend of a class template. For this example, you can make the operator a friend of the `Grid` class template. However, both `Grid` and the `operator+` are templates. What you really want is for each instantiation of `operator+` for a particular type `T` to be a friend of the `Grid` template instantiation for that same type. The syntax looks like this:

```
template <typename T>
class Grid
{
    public:
        friend Grid operator+<T>(const Grid& lhs, const Grid& rhs);
        // Omitted for brevity
};
```

This friend declaration is tricky: you're saying that, for an instance of the class template with type `T`, the `T` instantiation of `operator+` is a friend. In other words, there is a one-to-one mapping of friends between the class instantiations and the function instantiations. Note particularly the explicit template specification `<T>` on `operator+`. This syntax tells the compiler that `operator+` is itself a template.

This friend `operator+` can be tested as follows. The following code first defines two helper function templates: `fillGrid()`, which fills any `Grid` with increasing numbers, and `printGrid()`, which prints any `Grid` to the console.

```
template <typename T> void fillGrid(Grid<T>& grid)
{
    T index { 0 };
    for (size_t y { 0 }; y < grid.getHeight(); ++y) {
        for (size_t x { 0 }; x < grid.getWidth(); ++x) {
            grid.at(x, y) = ++index;
        }
    }
}
```

```
template <typename T> void printGrid(const Grid<T>& grid)
{
    for (size_t y { 0 }; y < grid.getHeight(); ++y) {
        for (size_t x { 0 }; x < grid.getWidth(); ++x) {
            const auto element { grid.at(x, y) };
            if (element.has_value()) {
                print("{}", element.value());
            } else {
                print("n/a");
            }
        }
        print("\n");
    }
}
```

```
```cpp
int main()
{
    Grid<int> grid1 { 2, 2 };
    Grid<int> grid2 { 3, 3 };

    fillGrid(grid1);
    printGrid(grid1);
    fillGrid(grid2);
    printGrid(grid2);

    auto result { grid1 + grid2 };
    printGrid(result);
}
```
```

## More on Template Type Parameter Deduction

The compiler deduces the type of function template parameters based on the arguments passed to the function template. Template parameters that cannot be deduced have to be specified explicitly.

For example, the following add() function template requires three template parameters: the type of the return value and the types of the two operands:

```
```cpp
template <typename RetType, typename T1, typename T2>
RetType add(const T1& t1, const T2& t2) { return t1 + t2; }
```
```

You can call this function template specifying all three parameters as follows:

```
```cpp
auto result { add<long long, int, int>(1, 2) };
```
```

However, because the template parameters T1 and T2 are parameters to the function, the compiler can deduce those two parameters, so you can call add() by only specifying the type for the return value:

```
```cpp
auto result { add<long long>(1, 2) };
```
```

This works only when the parameters to deduce are last in the list of parameters. Suppose the function template is defined as follows:

```
```cpp
template <typename T1, typename RetType, typename T2>
RetType add(const T1& t1, const T2& t2) { return t1 + t2; }
```
```

You have to specify RetType, because the compiler cannot deduce that type. However, because RetType is the second parameter, you have to explicitly specify T1 as well:

```
```cpp
auto result { add<int, long long>(1, 2) };
```
```

You can also provide a default value for the return type template parameter so that you can add() without specifying any types:

```
```cpp
template <typename RetType = long long, typename T1, typename T2>
RetType add(const T1& t1, const T2& t2) { return t1 + t2; }
...
auto result { add(1, 2) };
```
```

## Return Type of Function Templates

Continuing the example of the add() function template, wouldn’t it be nice to let the compiler deduce the type of the return value? It would; however, the return type depends on the template type parameters, so how can you do this? For example, take the following function template:

```
```cpp
template <typename T1, typename T2>
RetType add(const T1& t1, const T2& t2) { return t1 + t2; }
```
```

In this example, RetType should be the type of the expression t1+t2, but you don't know this because you don't know what T1 and T2 are.

As discussed in Chapter 1, since C++14 you can ask the compiler to automatically deduce the return type for a function. So you can simply write add() as follows:

```
template <typename T1, typename T2>
auto add(const T1& t1, const T2& t2) { return t1 + t2; }
```

However, using auto to deduce the type of an expression strips away reference and const qualifiers, while decltype does not strip those. This stripping is fine for the add() function template because operator+ usually returns a new object anyway, but this stripping might not be desirable for certain other function templates, so let's see how you can avoid it.

Before continuing with the function template examples, however, let's first look at the differences between auto and decltype using a non-template example. Suppose you have the following function:

```
const std::string message("Test");
const std::string& getString() { return message; }
```

You can call getString() and store the result in a variable with the type specified as auto as follows:

```
auto s1 { getString() };
```

Because auto strips reference and const qualifiers, s1 is of type string, and thus a copy is made. If you want a reference-to-const, you can explicitly make it a reference and mark it const as follows:

```
const auto& s2 { getString() };
```

An alternative solution is to use decltype(), which does not strip anything:

```
decltype(getString()) s3 { getString() };
```

In this case, s3 is of type const string; however, there is code duplication because you need to specify getString() twice, which can be cumbersome when getString() is a more complicated expression. This is solved with decltype(auto):

```
decltype(auto) s4 { getString() };
```

s4 is also of type const string&.

So, with this knowledge, we can write our add() function template using decltype(auto) to avoid stripping any const and reference qualifiers:

```
template <typename T1, typename T2>
decltype(auto) add(const T1& t1, const T2& t2) { return t1 + t2; }
```

Before C++14—that is, before function return type deduction and decltype(auto) were supported—the problem was solved using decltype( expression ), introduced with C++11. For example, you would think you could write the following:

```
template <typename T1, typename T2>
decltype(t1+t2) add(const T1& t1, const T2& t2) { return t1 + t2; }
```

However, this is wrong. You are using t1 and t2 in the beginning of the prototype line, but these are not yet known. t1 and t2 become known once the semantic analyzer reaches the end of the parameter list.

This problem used to be solved with the alternative function syntax. Note that with this syntax, auto is used at the beginning of the prototype line, and the actual return type is specified after the parameter list (trailing return type); thus, the names of the parameters (and their types, and consequently, the type t1+t2) are known:

```
template <typename T1, typename T2>
auto add(const T1& t1, const T2& t2) -> decltype(t1+t2)
{
    return t1 + t2;
}
```

Another option is to use std::declval<>().(), which returns an rvalue reference to the type you requested. This is not a fully constructed object, as no constructor gets called! You cannot use the object at run time. You should only use it, for example, in combination with decltype(). It comes in handy in generic code and when you need to create an object of some unknown type. In that case, you can’t call any sensible constructor as you don’t know what constructors the unknown type supports. Let’s look at an example. The earlier add() code snippet with an explicit return type of decltype(t1+t2) at the beginning of the prototype line doesn’t compile because the names t1 and t2 are not yet known at that time. To remedy this, you can use declval<>() as follows:

```
template <typename T1, typename T2>
decltype(std::declval<T1>() + std::declval<T2>()) add(const T1& t1, const T2& t2)
{
    return t1 + t2;
}
```

> NOTE Now that C++ supports auto return type deduction and decltype(auto), it is recommended to use one of these mechanisms, instead of the alternative function syntax or declval<>().

## Abbreviated Function Template Syntax

The abbreviated function template syntax makes writing function templates easier. Let’s take another look at the add() function template from the previous section:

```
template <typename T1, typename T2>
decltype(auto) add(const T1& t1, const T2& t2) { return t1 + t2; }
```

Looking at this, it’s a rather verbose syntax to specify a simple function template. With the abbreviated function template syntax, this can be written more elegantly as follows:

```
decltype(auto) add(const auto& t1, const auto& t2) { return t1 + t2; }
```

With this syntax, there is no template header, template<>, anymore to specify template parameters. Instead, where previously the implementation used T1 and T2 as types for the parameters of the function, they are now specified as auto. This abbreviated syntax is just syntactical sugar; the compiler
