```
template <typename E, std::size_t WIDTH2, std::size_t HEIGHT2>
Grid& operator=(const Grid<E, WIDTH2, HEIGHT2>& rhs);

void swap(Grid& other) noexcept;

std::optional<T>& at(std::size_t x, std::size_t y);
const std::optional<T>& at(std::size_t x, std::size_t y) const;

std::size_t getHeight() const { return HEIGHT; }
std::size_t getWidth() const { return WIDTH; }

private:
    void verifyCoordinate(std::size_t x, std::size_t y) const;

    std::optional<T> m_cells[WIDTH][HEIGHT];
};
```

This new definition includes member function templates for the copy constructor and assignment operator, plus a helper member function swap(). Note that the non-parameterized copy constructor and assignment operator are explicitly defaulted (because of the user-declared destructor). They simply copy or assign m_cells from the source to the destination, which is exactly the semantics you want for two grids of the same size.

Here is the parametrized copy constructor:

```
template <typename T, std::size_t WIDTH, std::size_t HEIGHT>
template <typename E, std::size_t WIDTH2, std::size_t HEIGHT2>
Grid<T, WIDTH, HEIGHT>::Grid(const Grid<E, WIDTH2, HEIGHT2>& src)
{
    for (std::size_t i = 0; i < WIDTH; ++i) {
        for (std::size_t j = 0; j < HEIGHT; ++j) {
            if (i < WIDTH2 && j < HEIGHT2) {
                m_cells[i][j] = src.at(i, j);
            } else {
                m_cells[i][j].reset();
            }
        }
    }
}
```

Note that this copy constructor copies only WIDTH and HEIGHT elements in the x and y dimensions, respectively, from src, even if src is bigger than that. If src is smaller in either dimension, the std::optional objects in the extra spots are reset using the reset() member function.

Here are the implementations of swap() and operator=:

```
template <typename T, std::size_t WIDTH, std::size_t HEIGHT>
void Grid<T, WIDTH, HEIGHT>::swap(Grid& other) noexcept
{
    std::swap(m_cells, other.m_cells);
}

template <typename T, std::size_t WIDTH, std::size_t HEIGHT>
template <typename E, std::size_t WIDTH2, std::size_t HEIGHT2>
Grid<T, WIDTH, HEIGHT>::operator=(
```