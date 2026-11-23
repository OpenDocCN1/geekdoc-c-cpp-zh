```
if (y >= m_height) {
    throw std::out_of_range {
        std::format("y ({}) must be less than height ({}).", y, m_height)};
    }
}
```

```
template <typename T, GridContainerType Container>
const typename Container::value_type&
Grid<T, Container>::at(std::size_t x, std::size_t y) const
{
    verifyCoordinate(x, y);
    return m_cells[x + y * m_width];
}
```

```
template <typename T, GridContainerType Container>
typename Container::value_type&
Grid<T, Container>::at(std::size_t x, std::size_t y)
{
    return const_cast<typename Container::value_type&>(
        std::as_const(*this).at(x, y));
}
```

Now you can instantiate and use Grid objects like this:

```
Grid<int, vector<optional<int>>> myIntVectorGrid;
Grid<int, deque<optional<int>>> myIntDequeGrid;

myIntVectorGrid.at(3, 4) = 5;
println("{}", myIntVectorGrid.at(3, 4).value_or(0));

myIntDequeGrid.at(1, 2) = 3;
println("{}", myIntDequeGrid.at(1, 2).value_or(0));

Grid<int, vector<optional<int>>> grid2 { myIntVectorGrid };
grid2 = myIntVectorGrid;
```

You could try to instantiate the Grid class template with double for the Container template type parameter:

```
Grid<int, double> test; // WILL NOT COMPILE
```

This line does not compile. The compiler complains that the type double does not satisfy the constraints of the concept associated with the Container template type parameter.

Just as with function parameters, you can give template parameters default values. For example, you might want to say that the default container for a Grid is a vector. The class template definition then looks like this:

```
export template <typename T,
class GridContainerType Container = std::vector<std::optional<T>>>;

class Grid
{
    // Everything else is the same as before.
};
```