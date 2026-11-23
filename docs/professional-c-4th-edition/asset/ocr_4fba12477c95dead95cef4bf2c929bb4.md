When you specialize a template, you don’t “inherit” any code: Specializations are not like derivations. You must rewrite the entire implementation of the class. There is no requirement that you provide methods with the same names or behavior. As an example, the const char* specialization of Grid implements the `at()` methods by returning an `std::optional<std::string>`, not an `std::optional<const char*>`. As a matter of fact, you could write a completely different class with no relation to the original. Of course, that would abuse the template specialization ability, and you shouldn’t do it without good reason. Here are the implementations for the methods of the `const char*` specialization. Unlike in the template definitions, you do not repeat the `template<>` syntax before each method definition.

```
Grid::const char*>::Grid(size_t width, size_t height)
: mWidth(width), mHeight(height)
{
    mCells.resize(mWidth);
    for (auto column : mCells) {
        column.resize(mHeight);
    }
}
```

```
void Grid::const char*>::verifyCoordinate(size_t x, size_t y) const
{
    if (x >= mWidth || y >= mHeight) {
        throw std::out_of_range("");
    }
}
```

```
const std::optional<std::string>& Grid::const char*>::at(
    size_t x, size_t y) const
{
    verifyCoordinate(x, y);
    return mCells[x][y];
}
```

```
std::optional<std::string>& Grid::const char*>::at(size_t x, size_t y)
{
    return std::as_const(*this).at(x, y);
}
```

This section discussed how to use class template specialization. Template specialization allows you to write a special implementation for a template, with the template types replaced by specific types. Chapter 22 continues the discussion of specialization with a more advanced feature called *partial specialization*.

# Deriving from Class Templates

You can inherit from class templates. If the derived class inherits from the template itself, it must be a template as well. Alternatively, you can derive from a specific instantiation of the class template, in which case your derived class does not need to be a template. As an example of the former, suppose you decide that the generic Grid class doesn’t provide enough functionality to use as a game board.