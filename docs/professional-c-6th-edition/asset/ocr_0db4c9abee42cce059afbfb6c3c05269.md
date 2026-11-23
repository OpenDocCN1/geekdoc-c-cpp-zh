The trickiest aspect of the implementation, other than the template recursion itself, is appropriately sizing each dimension of the grid. This implementation creates the N-dimensional grid with every dimension of equal size. It's significantly more difficult to specify a separate size for each dimension. A user should have the ability to create a grid with a specified size, such as 20 or 50. Thus, the constructor takes an integer size parameter. The resize() member function is modified to resize m_elements and to initialize each element with NDGrid<T, N-1> { newSize }, which recursively resizes all dimensions of the grid to the new size.

```
export template <typename T, std::size_t N>
class NDGrid final
{
    public:
        explicit NDGrid(std::size_t size = DefaultSize) { resize(size); }

        NDGrid<T, N-1>& operator[] (std::size_t x) { return m_elements[x]; }
        const NDGrid<T, N-1>& operator[] (std::size_t x) const {
            return m_elements[x];
        }

        void resize(std::size_t newSize)
        {
            m_elements.resize(newSize, NDGrid<T, N-1> { newSize });
        }

        std::size_t getSize() const { return m_elements.size(); }

    private:
        static constexpr std::size_t DefaultSize { 10 };

    std::vector<NDGrid<T, N-1>> m_elements;
};
```

The template definition for the base case is a partial specialization for dimension 1. The following shows the definition and implementation. You must rewrite a lot of code because a specialization never inherits any code from the primary template. Highlights show the differences from the non-specialized NDGrid.

```
export template <typename T>
class NDGrid<T, 1> final
{
    public:
        explicit NDGrid(std::size_t size = DefaultSize) { resize(size); }

        T& operator[] (std::size_t x) { return m_elements[x]; }
        const T& operator[] (std::size_t x) const { return m_elements[x]; }

        void resize(std::size_t newSize) { m_elements.resize(newSize); }
        std::size_t getSize() const { return m_elements.size(); }

    private:
        static constexpr std::size_t DefaultSize { 10 };

    std::vector<T> m_elements;
};
```

Here the recursion ends: the element type is T, not another template instantiation.