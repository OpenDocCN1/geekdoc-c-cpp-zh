
```cpp
// Print all data of foo to the console, including
// private and protected data members.
}
```

You write this function outside the class definition just like any other function, except that you can directly access `private` and `protected` members of `Foo`. You don't repeat the `friend` keyword in the function definition.

Note that a class needs to know which other classes, member functions, or functions want to be its friends; a class, member function, or function cannot declare itself to be a friend of some other class to gain access to non-public members of that class.

`friend` classes and functions are easy to abuse; they allow you to violate the principle of encapsulation by exposing internals of your class to other classes or functions. Thus, you should use them only in limited circumstances. Some use cases are shown throughout this chapter.

## DYNAMIC MEMORY ALLOCATION IN OBJECTS

Sometimes you don't know how much memory you will need before your program actually runs. As you read in Chapter 7, “Memory Management,” the solution is to dynamically allocate as much space as you need during program execution. Classes are no exception. Sometimes you don't know how much memory an object will need when you write the class. In that case, the object should dynamically allocate memory. Dynamically allocated memory in objects provides several challenges, including freeing the memory, handling object copying, and handling object assignment.

## The Spreadsheet Class

Chapter 8 introduces the `SpreadsheetCell` class. This chapter moves on to write the `Spreadsheet` class. As with the `SpreadsheetCell` class, the `Spreadsheet` class evolves throughout this chapter. Thus, the various attempts do not always illustrate the best way to do each aspect of class writing.

To start, a `Spreadsheet` is simply a two-dimensional array of `SpreadsheetCell`s, with member functions to set and retrieve cells at specific locations in the `Spreadsheet`. Although most spreadsheet applications use lines in one direction and numbers in the other to refer to cells, this `Spreadsheet` uses numbers in both directions.

The first line of the `Spreadsheet.cpp` module interface file defines the name of the module:

```cpp
export module spreadsheet;
```

The `Spreadsheet` class needs access to the `SpreadsheetCell` class, so it needs to import the `spreadsheet_cell` module. Additionally, to make the `SpreadsheetCell` class visible to users of the `spreadsheet` module, the `spreadsheet_cell` module is imported and exported with the following funny-looking syntax:

```cpp
export import spreadsheet_cell;
```

The `Spreadsheet` class uses the `std::size_t` type, which is defined in the C header called `<cstddef>`. You can get access to it with the following import:

```cpp
import std;
```

Finally, here is a first attempt at a definition of the Spreadsheet class:

```cpp
export class Spreadsheet
{
public:
	Spreadsheet(std::size_t width, std::size_t height);
	void setCellAt(std::size_t x, std::size_t y, const SpreadsheetCell& cell);
	SpreadsheetCell& getCellAt(std::size_t x, std::size_t y);
private:
	bool inRange(std::size_t value, std::size_t upper) const;
	std::size_t m_width { 0 };
	std::size_t m_height { 0 };
	SpreadsheetCell** m_cells { nullptr };
};
```

> **NOTE** The Spreadsheet class uses normal pointers for the m_cells array. This is done throughout this chapter to show the consequences and to explain how to handle resources, such as dynamic memory, in classes. In production code, you should use one of the standard C++ containers, like std::vector, which greatly simplifies the implementation of Spreadsheet, but then you wouldn’t learn how to correctly handle dynamic memory using raw pointers. In modern C++, you should never use raw pointers with ownership semantics, but you might come across them in existing code, in which case you need to know how to work with them.

Note that the Spreadsheet class does not contain a standard two-dimensional array of SpreadsheetCells. Instead, it contains a SpreadsheetCell** data member, which is a pointer to a pointer representing an array of arrays. This is because each Spreadsheet object might have different dimensions, so the constructor of the class must dynamically allocate the two-dimensional array based on the client-specified height and width.

To dynamically allocate a two-dimensional array, you need to write the following code. Note that in C++, unlike in Java, it’s not possible to simply write new SpreadsheetCell[m_width][m_height].

```cpp
Spreadsheet::Spreadsheet(size_t width, size_t height)
	: m_width { width }, m_height { height }
{
	m_cells = new SpreadsheetCell*[m_width];
	for (size_t i { 0 }; i < m_width; ++i) {
		m_cells[i] = new SpreadsheetCell[m_height];
	}
}
```

Figure 9.1 shows the resulting memory layout for a Spreadsheet called s1 on the stack with width 4 and height 3.

The implementations of the inRange() and the set and retrieval member functions are straightforward:

```cpp
bool Spreadsheet::inRange(size_t value, size_t upper) const
{
    return value < upper;
}
```

```cpp
void Spreadsheet::setCellAt(size_t x, size_t y, const SpreadsheetCell& cell)
{
    if (!inRange(x, m_width)) {
        throw out_of_range {
            format("{} must be less than width ({}).", x, m_width) };
    }
    if (!inRange(y, m_height)) {
        throw out_of_range {
            format("{} must be less than height ({}).", y, m_height) };
    }
    m_cells[x][y] = cell;
}
```

```cpp
SpreadsheetCell& Spreadsheet::getCellAt(size_t x, size_t y)
{
    if (!inRange(x, m_width)) {
        throw out_of_range {
            format("{} must be less than width ({}).", x, m_width) };
    }
    if (!inRange(y, m_height)) {
        throw out_of_range {
            format("{} must be less than height ({}).", y, m_height) };
    }
    return m_cells[x][y];
}
```

![](img/1e3dba313b3eae12647163eeefc3f762_350_0.png)

### FIGURE 9.1

setCellAt() and getCellAt() both use a helper function called inRange() to check that x and y represent valid coordinates in the spreadsheet. Attempting to access an array element at an out-of-range index will cause the program to malfunction. This example uses exceptions, which are introduced in Chapter 11, “A Crash Course in C++ and the Standard Library,” and described in detail in Chapter 14, “Handling Errors.”

If you look at the setCellAt() and getCellAt() implementations, you see there is some clear code duplication. Chapter 6, “Designing for Reuse,” explains that code duplication should be avoided at

all costs. So, let's follow that guideline. Instead of a helper function called inRange(), let's define the following verifyCoordinate() member function:

```cpp
void verifyCoordinate(std::size_t x, std::size_t y) const;
```

The implementation checks the given coordinate and throws an exception if the coordinate is invalid:

```cpp
void Spreadsheet::verifyCoordinate(size_t x, size_t y) const
{
    if (x >= m_width) {
        throw out_of_range {
            format("{} must be less than width ({}).", x, m_width) };
    }
    if (y >= m_height) {
        throw out_of_range {
            format("{} must be less than height ({}).", y, m_height) };
    }
}
```

The setCellAt() and getCellAt() implementations can now be simplified:

```cpp
void Spreadsheet::setCellAt(size_t x, size_t y, const SpreadsheetCell& cell)
{
    verifyCoordinate(x, y);
    m_cells[x][y] = cell;
}
```

```cpp
SpreadsheetCell& Spreadsheet::getCellAt(size_t x, size_t y)
{
    verifyCoordinate(x, y);
    return m_cells[x][y];
}
```

## Freeing Memory with Destructors

Whenever you are finished with dynamically allocated memory, you should free it. If you dynamically allocate memory in an object, the place to free that memory is in the destructor. The compiler guarantees that the destructor is called when the object is destroyed. The following is the destructor added to the Spreadsheet class definition:

```cpp
export class Spreadsheet
{
public:
    Spreadsheet(std::size_t width, std::size_t height);
    ~Spreadsheet();    // Code omitted for brevity
};
```

The destructor has the same name as the name of the class (and of the constructors), preceded by a tilde (~). The destructor takes no arguments, and there can be only one of them. Destructors should never throw any exceptions for reasons explained in detail in Chapter 14.

Here is the implementation of the Spreadsheet class destructor:
