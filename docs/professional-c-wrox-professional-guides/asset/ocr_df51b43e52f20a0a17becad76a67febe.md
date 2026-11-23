You could specialize this template class for char* C-style strings like this:

```
#include "Grid.h" // The file containing the Grid template definition
template <size_t WIDTH, size_t HEIGHT>
class Grid<char*, WIDTH, HEIGHT>
{
public:
    Grid();
    Grid(const Grid<char*, WIDTH, HEIGHT>& src);
    virtual ~Grid();
    Grid<char*, WIDTH, HEIGHT>& operator=(
        const Grid<char*, WIDTH, HEIGHT>& rhs);
    void setElementAt(size_t x, size_t y, char* inElem);
    char* getElementAt(size_t x, size_t y) const;
    size_t getHeight() const { return HEIGHT; }
    size_t getWidth() const { return WIDTH; }
protected:
    void copyFrom(const Grid<char*, WIDTH, HEIGHT>& src);
    char* mCells[WIDTH][HEIGHT];
};
```

Code snippet from GridPartialString/GridString.h

In this case, you are not specializing all the template parameters. Therefore, your template line looks like this:

```
template <size_t WIDTH, size_t HEIGHT>
class Grid<char*, WIDTH, HEIGHT>
```

Note that the template has only two parameters: WIDTH and HEIGHT. However, you're writing a Grid class for three arguments: T, WIDTH, and HEIGHT. Thus, your template parameter list contains two parameters, and the explicit Grid<char*, WIDTH, HEIGHT> contains three arguments. When you instantiate the template, you must still specify three parameters. You can't instantiate the template with only height and width:

```
Grid<int, 2, 2> myIntGrid; // Uses the original Grid
Grid<char*, 2, 2> myStringGrid; // Uses the partial specialization for char *s
Grid<2, 3> test; // DOES NOT COMPILE! No type specified.
```

Code snippet from GridPartialString/GridTestString.cpp

Yes, the syntax is confusing. And it gets worse. In partial specializations, unlike in full specializations, you include the template line in front of every method definition:

```
template <size_t WIDTH, size_t HEIGHT>
class Grid<char*, WIDTH, HEIGHT>::Grid()
{
    for (size_t i = 0; i < WIDTH; i++) {
        for (size_t j = 0; j < HEIGHT; j++) {
```