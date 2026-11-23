
```cpp
optional<size_t> Find(const char* value, const char** arr, size_t size)
{
    for (size_t i = 0; i < size; ++i) {
        if (strcmp(arr[i], value) == 0) {
            return i; // Found it; return the index.
        }
    }
    return {}; // failed to find it; return empty optional.
}
```

Suppose that you want to customize Find() so that it dereferences pointers to use operator== directly on the objects pointed to. The correct way to implement this behavior is to overload the Find() function template with another, more specialized, function template:

```cpp
template <typename T>
optional<size_t> Find(T* value, T* const* arr, size_t size)
{
    for (size_t i = 0; i < size; ++i) {
        if (*arr[i] == *value) {
            return i; // Found it; return the index.
        }
    }
    return {}; // failed to find it; return empty optional.
}
```

NOTE Between all overloads, the compiler always chooses the “most specific” one to call. If a non-template overload is just as specific as a function template instantiation, then the compiler prefers the non-template overload.

The following code calls Find() several times. The comments say which overload of Find() is called.

```cpp
optional<size_t> res;

int myInt[3], intArray[]{1, 2, 3, 4};
size_t sizeArray{size(intArray)};
res = Find(myInt, intArray, sizeArray); // calls Find<int> by deduction
res = Find<int>(myInt, intArray, sizeArray); // calls Find<int> explicitly

double MyDouble{5.6}, doubleArray[]{1.2, 3.4, 5.7, 7.5};
sizeArray = size(doubleArray);
// calls Find<double> by deduction
res = Find(myDouble, doubleArray, sizeArray);
// calls Find<double> explicitly
res = Find<double>(myDouble, doubleArray, sizeArray);

const char* word{"two"};
const char* words[]{"one", "two", "three", "four"};
sizeArray = size(words);
// calls Find<const char*> explicitly
res = Find<const char*>(word, words, sizeArray);
// calls overloaded Find for const char*
res = Find(word, words, sizeArray);

int* myPointer{&myInt}, *pointerArray[]{&myInt, &myInt};
sizeArray = size(pointerArray);
// calls the overloaded Find for pointers
res = Find(myPointer, pointerArray, sizeArray);

SpreadsheetCell cell1{10};
SpreadsheetCell cellArray[]{SpreadsheetCell{4}, SpreadsheetCell{10}};
sizeArray = size(cellArray);
// calls Find<SpreadsheetCell> by deduction
res = Find(cell1, cellArray, sizeArray);
// calls Find<SpreadsheetCell> explicitly
res = Find<SpreadsheetCell>(cell1, cellArray, sizeArray);

SpreadsheetCell* cellPointer{&cell1};
SpreadsheetCell* cellPointerArray[]{&cell1, &cell1};
sizeArray = size(cellPointerArray);
// calls the overloaded Find for pointers
res = Find(cellPointer, cellPointerArray, sizeArray);
```

## TEMPLATE RECURSION

Templates in C++ provide capabilities that go far beyond the simple class and function templates you have seen so far in this chapter and Chapter 12. One of these capabilities is template recursion. Template recursion is similar to function recursion, in which a function is defined in terms of calling itself with a slightly easier version of the problem. This section first provides a motivation for template recursion and then shows how to implement it.

### An N-Dimensional Grid: First Attempt

Up to now, the grid class template supports only two dimensions, which limits its usefulness. What if you want to write a 3-D tic-tac-toe game or write a math program with four-dimensional matrices? You could, of course, write a templated or non-templated class for each of those dimensions. However, that would repeat a lot of code. Another approach would be to write only a single-dimensional grid. Then, you could create a Grid of any dimension by instantiating the Grid with another Grid as its element type. This Grid element type could itself be instantiated with a Grid as its element type, and so on. Here is the implementation of a OneDGrid class template. It's simply a one-dimensional version of the Grid class template from earlier examples, with the addition of a resize() member function, and the substitution of operator[] for at(). Just as with Standard Library containers such as vector, the operator[] implementation does not perform any bounds checking. For this example, m_elements stores instances of T instead of instances of std::optional<T>.

```cpp
export template <typename T>
class OneDGrid final
{
    public:
        explicit OneDGrid(std::size_t size = DefaultSize) { resize(size); }

        T& operator[](std::size_t x) { return m_elements[x]; }
        const T& operator[](std::size_t x) const { return m_elements[x]; }

        void resize(std::size_t newSize) { m_elements.resize(newSize); }
        std::size_t getSize() const { return m_elements.size(); }

        static constexpr std::size_t DefaultSize{10};

    private:
        std::vector<T> m_elements;
};
```

With this implementation of OneDGrid, you can create multidimensional grids like this:

```cpp
OneDGrid<int> singleDGrid;
OneDGrid<OneDGrid<int>> twoDGrid;
OneDGrid<OneDGrid<OneDGrid<int>>> threeDGrid;
singleDGrid[3] = 5;
twoDGrid[3][3] = 5;
threeDGrid[3][3][3] = 5;
```

This code works fine, but the declarations are messy. As the next section explains, we can do better.

### A Real N-Dimensional Grid

You can use template recursion to write a “real” N-dimensional grid because dimensionality of grids is essentially recursive. You can see that in this declaration:

```cpp
OneDGrid<OneDGrid<OneDGrid<int>>> threeDGrid;
```

You can think of each nested OneDGrid as a recursive step, with the OneDGrid of int as the base case. In other words, a three-dimensional grid is a single-dimensional grid of single-dimensional grids of single-dimensional grids of ints. Instead of requiring the user to do this recursion, you can write a class template that does it for you. You can then create N-dimensional grids like this:

```cpp
NDGrid<int, 1> singleDGrid;
NDGrid<int, 2> twoDGrid;
NDGrid<int, 3> threeDGrid;
```

The NDGrid class template takes a type for its element and an integer specifying its “dimensionality.” The key insight here is that the element type of the NDGrid is not the element type specified in the template parameter list, but is in fact another NDGrid of dimensionality one less than the current one. In other words, a three-dimensional grid is a vector of two-dimensional grids; the two-dimensional grids are each vectors of one-dimensional grids.

With recursion, you need a base case. You can write a partial specialization of NDGrid for dimensionality of 1, in which the element type is not another NDGrid, but is in fact the element type specified by the template parameter.

The following shows the NDGrid class template definition and implementation, with highlights showing where it differs from the OneDGrid shown in the previous section. The m_elements data member is now a vector of NDGrid<T, N-1>; this is the recursive step. Also, operator[] returns a reference to the element type, which is again NDGrid<T, N-1>, not T.

The trickiest aspect of the implementation, other than the template recursion itself, is appropriately sizing each dimension of the grid. This implementation creates the N-dimensional grid with every dimension of equal size. It's significantly more difficult to specify a separate size for each dimension. A user should have the ability to create a grid with a specified size, such as 20 or 50. Thus, the constructor takes an integer size parameter. The resize() member function is modified to resize m_elements and to initialize each element with NDGrid<T, N-1>{newSize}, which recursively resizes all dimensions of the grid to the new size.

```cpp
export template <typename T, std::size_t N>
class NDGrid final
{
    public:
        explicit NDGrid(std::size_t size = DefaultSize) { resize(size); }

        NDGrid<T, N-1>& operator[](std::size_t x) { return m_elements[x]; }
        const NDGrid<T, N-1>& operator[](std::size_t x) const {
            return m_elements[x];
        }

        void resize(std::size_t newSize)
        {
            m_elements.resize(newSize, NDGrid<T, N-1>{newSize});
        }

        std::size_t getSize() const { return m_elements.size(); }

    private:
        static constexpr std::size_t DefaultSize{10};

    std::vector<NDGrid<T, N-1>> m_elements;
};
```

The template definition for the base case is a partial specialization for dimension 1. The following shows the definition and implementation. You must rewrite a lot of code because a specialization never inherits any code from the primary template. Highlights show the differences from the non-specialized NDGrid.

```cpp
export template <typename T>
class NDGrid<T, 1> final
{
    public:
        explicit NDGrid(std::size_t size = DefaultSize) { resize(size); }

        T& operator[](std::size_t x) { return m_elements[x]; }
        const T& operator[](std::size_t x) const { return m_elements[x]; }

        void resize(std::size_t newSize) { m_elements.resize(newSize); }
        std::size_t getSize() const { return m_elements.size(); }

    private:
        static constexpr std::size_t DefaultSize{10};

    std::vector<T> m_elements;
};
```

Here the recursion ends: the element type is T, not another template instantiation.
