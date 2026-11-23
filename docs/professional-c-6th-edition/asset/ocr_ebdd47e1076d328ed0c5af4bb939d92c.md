operators are required. As usual, the copy assignment operator uses the copy-and-swap idiom, and the move assignment operator uses the move-and-swap idiom, as discussed in Chapter 9, “Mastering Classes and Objects,” which requires a noexcept swap() member function.

```
export template <typename U>
class Grid<U*>
{
public:
    explicit Grid(std::size_t width = DefaultWidth,
                  std::size_t height = DefaultHeight);
    virtual ~Grid() = default;

    // Copy constructor and copy assignment operator.
    Grid(const Grid& src);
    Grid& operator=(const Grid& rhs);

    // Move constructor and move assignment operator.
    Grid(Grid&& src) noexcept;
    Grid& operator=(Grid&& rhs) noexcept;

    void swap(Grid& other) noexcept;

    std::unique_ptr<U>& at(std::size_t x, std::size_t y);
    const std::unique_ptr<U>& at(std::size_t x, std::size_t y) const;

    std::size_t getHeight() const { return m_height; }
    std::size_t getWidth() const { return m_width; }

    static constexpr std::size_t DefaultWidth { 10 };
    static constexpr std::size_t DefaultHeight { 10 };

private:
    void verifyCoordinate(std::size_t x, std::size_t y) const;

    std::vector<std::unique_ptr<U>> m_cells;
    std::size_t m_width { 0 }, m_height { 0 };
};
```

As usual, these two lines are the crux of the matter:

```
export template <typename U>
class Grid<U*>
```

This syntax states that this class template is a specialization of the Grid class template for all pointer types. Important to know, when you have an instantiation such as Grid<int*>, then U is int, not int*. That might be a bit unintuitive, but that’s the way it works.

Here is an example of using this partial specialization:

```
Grid<int> myIntGrid; // Uses the non-specialized grid.
Grid<int*> psGrid { 2, 2 }; // Uses the partial specialization for pointer types.

psGrid.at(0, 0) = make_unique<int>(1);
psGrid.at(0, 1) = make_unique<int>(2);
psGrid.at(1, 0) = make_unique<int>(3);
```