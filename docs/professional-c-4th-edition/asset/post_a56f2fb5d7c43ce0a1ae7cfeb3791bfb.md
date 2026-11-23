
## PUTTING IT ALL TOGETHER

Now that you've learned about error handling and exceptions, let's see it all coming together in a bigger example, a GameBoard class. This GameBoard class is based on the GameBoard class from Chapter 12. The implementation in Chapter 12 using a vector of vectors is the recommended implementation because even when an exception is thrown, the code is not leaking any memory due to the use of Standard Library containers. To be able to demonstrate handling memory allocation errors, the following version is adapted to use a raw pointer, GamePiece** mCells. First, here is the definition of the class without any exceptions:

```
class GamePiece {};

class GameBoard
{
public:
    // general-purpose GameBoard allows user to specify its dimensions
    explicit GameBoard(size_t width = kDefaultWidth,
                       size_t height = kDefaultHeight);
    GameBoard(const GameBoard& src);   // Copy constructor
    virtual ~GameBoard();
    GameBoard& operator=(const GameBoard& rhs); // Assignment operator

    GamePiece& at(size_t x, size_t y);
    const GamePiece& at(size_t x, size_t y) const;

    size_t getHeight() const { return mHeight; }
    size_t getWidth() const { return mWidth; }

    static const size_t kDefaultWidth = 100;
    static const size_t kDefaultHeight = 100;

    friend void swap(GameBoard& first, GameBoard& second) noexcept;

private:
    // Objects dynamically allocate space for the game pieces.
    GamePiece** mCells = nullptr;
    size_t mWidth = 0, mHeight = 0;
};
```

Note that you could also add move semantics to this GameBoard class. That would require adding a move constructor and move assignment operator, which both have to be noexcept. See Chapter 9 for details on move semantics.

Here are the implementations without any exceptions:

```
GameBoard::GameBoard(size_t width, size_t height)
    : mWidth(width), mHeight(height)
{
    mCells = new GamePiece*[mWidth];

    for (size_t i = 0; i < mWidth; i++) {
        mCells[i] = new GamePiece[mHeight];
    }
}
```

```
GameBoard::GameBoard(const GameBoard& src)
     : GameBoard(src.mWidth, src.mHeight)
{
    // The ctor-initializer of this constructor delegates first to the
    // non-copy constructor to allocate the proper amount of memory.
    //
    // The next step is to copy the data.
    for (size_t i = 0; i < mWidth; ++i) {
        for (size_t j = 0; j < mHeight; ++j) {
            mCells[i][j] = src.mCells[i][j];
        }
    }
}
```

```
GameBoard::~GameBoard()
{
    for (size_t i = 0; i < mWidth; ++i) {
        delete[] mCells[i];
    }
    delete[] mCells;
    mCells = nullptr;
    mWidth = mHeight = 0;
}
```

```
void swap(GameBoard& first, GameBoard& second) noexcept
{
    using std::swap;
    swap(first.mWidth, second.mWidth);
    swap(first.mHeight, second.mHeight);
    swap(first.mCells, second.mCells);
}
```

```
GameBoard& GameBoard::operator=(const GameBoard& rhs)
{
    // Check for self-assignment
    if (this == &rhs) {
        return *this;
    }
    // Copy-and-swap idiom
    GameBoard temp(rhs);      // Do all the work in a temporary instance
    swap(*this, temp);        // Commit the work with only non-throwing operations
    return *this;
}
```

```
const GamePiece& GameBoard::at(size_t x, size_t y) const
{
    return mCells[x][y];
}
```

```
GamePiece& GameBoard::at(size_t x, size_t y)
{
    return const_cast<GamePiece&>(std::as_const(*this).at(x, y));
}
```

Now, let's retrofit the preceding class to include error handling and exceptions. The constructors and operator= can all throw bad_alloc because they perform memory allocation directly or indirectly. The destructor, cleanup(), getHeight(), getWidth(), and swap() throw no exceptions. The verifyCoordinate() and at() methods throw out_of_range if the caller supplies an invalid coordinate. Here is the retrofitted class definition:

```
class GamePiece {};

class GameBoard
{
public:
    explicit GameBoard(size_t width = kDefaultWidth,
        size_t height = kDefaultHeight);
    GameBoard(const GameBoard& src);
    virtual ~GameBoard() noexcept;
    GameBoard& operator=(const GameBoard& rhs); // Assignment operator

    GamePiece& at(size_t x, size_t y);
    const GamePiece& at(size_t x, size_t y) const;

    size_t getHeight() const noexcept { return mHeight; }
    size_t getWidth() const noexcept { return mWidth; }

    static const size_t kDefaultWidth = 100;
    static const size_t kDefaultHeight = 100;

    friend void swap(GameBoard& first, GameBoard& second) noexcept;

private:
    void cleanup() noexcept;
    void verifyCoordinate(size_t x, size_t y) const;

    GamePiece** mCells = nullptr;
    size_t mWidth = 0, mHeight = 0;
};
```

Here are the implementations with exception handling:

```
GameBoard::GameBoard(size_t width, size_t height)
{
    mCells = new GamePiece*[width] {}; // Array is zero-initialized!

    // Don't initialize the mWidth and mHeight members in the ctor-
    // initializer. These should only be initialized when the above
    // mCells allocation succeeds!
    mWidth = width;
    mHeight = height;

    try
    {
        for (size_t i = 0; i < mWidth; i++) {
            mCells[i] = new GamePiece[mHeight];
        }
    } catch (...) {
        cleanup();
        // Nest any caught exception inside a bad_alloc exception.
        std::throw_with_nested(std::bad_alloc());
    }
}
```

```
GameBoard::GameBoard(const GameBoard& src)
: GameBoard(src.mWidth, src.mHeight)
{
// The ctor-initializer of this constructor delegates first to the
// non-copy constructor to allocate the proper amount of memory.

// The next step is to copy the data.
for (size_t i = 0; i < mWidth; ++i) {
    for (size_t j = 0; j < mHeight; ++j) {
        mCells[i][j] = src.mCells[i][j];
    }
}
}
```

```
GameBoard::~GameBoard() noexcept
{
    cleanup();
}
```

```
void GameBoard::cleanup() noexcept
{
    for (size_t i = 0; i < mWidth; ++i)
        delete[] mCells[i];
    delete[] mCells;
    mCells = nullptr;
    mWidth = mHeight = 0;
}
```

```
void GameBoard::verifyCoordinate(size_t x, size_t y) const
{
    if (x >= mWidth)
        throw out_of_range("x-coordinate beyond width");
    if (y >= mHeight)
        throw out_of_range("y-coordinate beyond height");
}
```

```
void swap(GameBoard& first, GameBoard& second) noexcept
{
    using std::swap;
    swap(first.mWidth, second.mWidth);
    swap(first.mHeight, second.mHeight);
    swap(first.mCells, second.mCells);
}
```

```
GameBoard& GameBoard::operator=(const GameBoard& rhs)
{
    // Check for self-assignment
    if (this == &rhs) {
        return *this;
    }

    // Copy-and-swap idiom
    GameBoard temp(rhs); // Do all the work in a temporary instance
    swap(*this, temp); // Commit the work with only non-throwing operations
    return *this;
}
```

```
const GamePiece& GameBoard::at(size_t x, size_t y) const
{
    verifyCoordinate(x, y);
    return mCells[x][y];
}
```

```
GamePiece& GameBoard::at(size_t x, size_t y)
{
    return const_cast<GamePiece&>(std::as_const(*this).at(x, y));
}
```

## SUMMARY

This chapter described the issues related to error handling in C++ programs, and emphasized that you must design and code your programs with an error-handling plan. By reading this chapter, you learned the details of C++ exceptions syntax and behavior. The chapter also covered some of the areas in which error handling plays a large role, including I/O streams, memory allocation, constructors, and destructors. Finally, you saw an example of error handling in a GameBoard class.

## 15

## Overloading C++ Operators

## WHAT'S IN THIS CHAPTER?

- Explaining operator overloading
- Rationale for overloading operators
- Limitations, caveats, and choices in operator overloading
- Summary of operators you can, cannot, and should not overload
- How to overload unary plus, unary minus, increment, and decrement
- How to overload the I/O stream operators (operator<< and operator>>)
- How to overload the subscripting (array index) operator
- How to overload the function call operator
- How to overload the dereferencing operators (* and ->)
- How to write conversion operators
- How to overload the memory allocation and deallocation operators

## WROX.COM DOWNLOADS FOR THIS CHAPTER

Please note that all the code examples for this chapter are available as a part of this chapter's code download on the book's website at www.wrox.com/go/proc++4e on the Download Code tab.
