```
explicit GameBoard(size_t width = kDefaultWidth,
                       size_t height = kDefaultHeight);
GameBoard(const GameBoard& src); // copy constructor
virtual ~GameBoard() = default; // virtual defaulted destructor
GameBoard& operator=(const GameBoard& rhs); // assignment operator
// Explicitly default a move constructor and assignment operator.
GameBoard(GameBoard&& src) = default;
GameBoard& operator=(GameBoard&& src) = default;

std::unique_ptr<GamePiece>& at(size_t x, size_t y);
const std::unique_ptr<GamePiece>& at(size_t x, size_t y) const;

size_t getHeight() const { return mHeight; }
size_t getWidth() const { return mWidth; }

static const size_t kDefaultWidth = 10;
static const size_t kDefaultHeight = 10;

friend void swap(GameBoard& first, GameBoard& second) noexcept;

private:
void verifyCoordinate(size_t x, size_t y) const;

std::vector<std::vector<std::unique_ptr<GamePiece>>> mCells;
size_t mWidth, mHeight;
};
};
```

In this implementation, at() returns a reference to the piece at a specified spot instead of a copy of the
piece. The GameBoard serves as an abstraction of a two-dimensional array, so it should provide array
access semantics by giving the actual object at an index, not a copy of the object. Client code should
not store this reference for future use because it might become invalid. Instead, client code should
call at() right before using the returned reference. This follows the design philosophy of the Standard
Library std::vector class.

NOTE This implementation of the class provides two versions of at(), one of
which returns a reference and one of which returns a const reference.

Here are the method definitions. Note that this implementation uses the copy-and-swap idiom for
the assignment operator, and Scott Meyer’s const_cast() pattern to avoid code duplication, both
of which are discussed in Chapter 9.

```
GameBoard::GameBoard(size_t width, size_t height)
    : mWidth(width), mHeight(height)
{
    mCells.resize(mWidth);
    for (auto& column : mCells) {
        column.resize(mHeight);
    }
}
```