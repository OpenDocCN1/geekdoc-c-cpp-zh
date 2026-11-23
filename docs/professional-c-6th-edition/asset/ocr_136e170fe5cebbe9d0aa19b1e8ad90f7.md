Alternate implementations of templates are called *template specializations*. You might find the syntax to be a little weird at first. When you write a class template specialization, you must specify that it's based on a template and that you are writing a version of the template for a particular type. Here is the syntax for a `const char*` specialization for Grid. For this implementation, the original Grid class template is moved to a module interface partition called `main`, while the specialization is in a module interface partition called `string`.

```
export module grid:string;
import std;
// When the template specialization is used, the original template must be
// visible too.
import :main;

export template <>
class Grid<const char*>
{
    public:
    explicit Grid(std::size_t width = DefaultWidth,
                  std::size_t height = DefaultHeight);
    virtual ~Grid() = default;

    // Explicitly default a copy constructor and assignment operator.
    Grid(const Grid& src) = default;
    Grid& operator=(const Grid& rhs) = default;

    // Explicitly default a move constructor and assignment operator.
    Grid(Grid&& src) = default;
    Grid& operator=(Grid&& rhs) = default;

    std::optional<std::string>& at(std::size_t x, std::size_t y);
    const std::optional<std::string>& at(std::size_t x, std::size_t y) const;

    std::size_t getHeight() const { return m_height; }
    std::size_t getWidth() const { return m_width; }

    static constexpr std::size_t DefaultWidth { 10 };
    static constexpr std::size_t DefaultHeight { 10 };

    private:
    void verifyCoordinate(std::size_t x, std::size_t y) const;

    std::vector<std::optional<std::string>> m_cells;
    std::size_t m_width { 0 }, m_height { 0 };
};
```

Note that you don't refer to any type variable, such as `T`, in the specialization: you work directly with `const char*`s and strings. One obvious question at this point is why this class still has a template header. That is, what good is the following syntax?

```
template <>
class Grid<const char*>
```

This syntax tells the compiler that this class is a `const char*` specialization of the Grid class template. Suppose that you didn't use that syntax and just tried to write this:

```
class Grid
```