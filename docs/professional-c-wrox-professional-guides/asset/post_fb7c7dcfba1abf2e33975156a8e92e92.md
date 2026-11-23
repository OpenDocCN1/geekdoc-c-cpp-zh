
Using this class in the following ways will result in compiler errors:

```
int main()
{
    MyClass* pI = new MyClass;
    MyClass* pArray = new MyClass[2];
    return 0;
}
```

Code snippet from Memory\ExplicitDelete\ExplicitDelete.cpp

## SUMMARY

This chapter summarized the rationale for operator overloading and provided examples and explanations for overloading the various categories of operators. We hope that this chapter taught you to appreciate the power that it gives you.

Throughout this book, operator overloading is used to provide abstractions, including iterators in Chapter 17 and smart pointers in Chapter 21.

The next chapter starts an in-depth discussion of another advanced C++ feature called templates.

## Writing Generic Code with Templates

## WHAT'S IN THIS CHAPTER?

- How to write template classes
- How the compiler processes templates
- How to organize template source code
- How to use non-type template parameters
- How to write templates of individual class methods
- How to write customizations of your class templates for specific types
- How to combine templates and inheritance
- How to write function templates
- How to make template functions friends of template classes
- How to write template aliases

C++ provides language support not only for object-oriented programming, but also for generic programming. As discussed in Chapter 4, the goal of generic programming is to write reusable code. The fundamental tools for generic programming in C++ are templates. Although not strictly an object-oriented feature, templates can be combined with object-oriented programming for powerful results. Many programmers consider templates to be the most difficult part of C++ and, for that reason, tend to avoid them.

This chapter provides the code details for fulfilling the design principle of generality discussed in Chapter 4 and used during the discussion of the standard template library in Chapters 11 through 17.

The next chapter delves into some of the more advanced template features, including:

- The three kinds of template parameters and their subtleties
- Partial specialization
- Function template deduction
- How to exploit template recursion
- Variadic templates
- Metaprogramming

## OVERVIEW OF TEMPLATES

The main programming unit in the procedural paradigm is the procedure or function. Functions are useful primarily because they allow you to write algorithms that are independent of specific values and can thus be reused for many different values. For example, the sqrt( ) function in C and C++ calculates the square root of a value supplied by the caller. A square root function that calculated only the square root of one number, like four, would not be particularly useful. The sqrt( ) function is written in terms of a parameter, which is a stand-in for whatever value the caller passes. Computer scientists say that functions parameterize values.

The object-oriented programming paradigm adds the concept of objects, which group related data and behaviors, but does not change the way functions and methods parameterize values.

Templates take the concept of parameterization a step further to allow you to parameterize on types as well as values. Types in C++ include primitives such as int and double, as well as user-defined classes such as SpreadsheetCell and CherryTree. With templates you can write code that is independent not only of the values it will be given, but also of the types of those values. For example, instead of writing separate stack classes to store ints, cars, and SpreadsheetCells, you can write one stack class definition that can be used for any of those types.

Although templates are an amazing language feature, templates in C++ are syntactically confusing, and many programmers overlook or avoid them.

This chapter will teach you about template support in C++ with an emphasis on the aspects that arise in the STL. Along the way, you will learn about some nifty features that you can employ in your programs aside from using the standard library.

## CLASS TEMPLATES

Class templates define a class where the types of some of the variables, methods and/or parameters to the methods are specified as parameters. Class templates are useful primarily for containers, or data structures, that store objects. This section uses a running example of a Grid container. In order to keep the examples reasonable in length and simple enough to illustrate specific points, different sections of the chapter will add features to the grid container that are not used in subsequent sections.

## Writing a Class Template

Suppose that you want a generic game board class that you can use as a chessboard, checkers board, Tic-Tac-Toe board, or any other two-dimensional game board. In order to make it general-purpose, you should be able to store chess pieces, checkers pieces, Tic-Tac-Toe pieces, or any type of game piece.

## Coding without Templates

Without templates, the best approach to build a generic game board is to employ polymorphism to store generic `GamePiece` objects. Then, you could subclass the pieces for each game from the `GamePiece` class. For example, in the chess game, the `ChessPiece` would be a subclass of `GamePiece`. Through polymorphism, the `GameBoard`, written to store `GamePiece`s, can also store `ChessPiece`s. Your class definition might look similar to the `Spreadsheet` class from Chapter 7, which used a dynamically allocated two-dimensional array as the underlying grid structure:

```
class GameBoard
{
public:
    // The general-purpose GameBoard allows the user to specify its dimensions
    // Board(size_t inWidth = kDefaultWidth,
    //         size_t inHeight = kDefaultHeight);
    GameBoard(const GameBoard& src); // Copy constructor
    virtual ~GameBoard();
    GameBoard& operator=(const GameBoard& rhs); // Assignment operator
    void setPieceAt(size_t x, size_t y, const GamePiece& inPiece);
    GamePiece& getPieceAt(size_t x, size_t y);
    const GamePiece& getPieceAt(size_t x, size_t y) const;
    size_t getWidth() const { return mWidth; }
    size_t getHeight() const { return mHeight; }

    static const size_t kDefaultWidth = 10;
    static const size_t kDefaultHeight = 10;

protected:
    void copyFrom(const GameBoard& src);

    // Objects dynamically allocate space for the game pieces.
    GamePiece** mCells;
    size_t mWidth, mHeight;
};
```

Code snippet from GameBoard/GameBoard.h

getPieceAt() returns a reference to the piece at a specified spot instead of a copy of the piece. The GameBoard serves as an abstraction of a two-dimensional array, so it should provide array access semantics by giving the actual object at an index, not a copy of the object. Returning a reference from getPieceAt() works perfectly in this example. However, you should be careful when you write a method that returns something by reference, to make sure the reference stays valid. For example, if the GameBoard class would support a resize() method, this method would reallocate memory for mCells. By doing this, all references previously returned from getPieceAt() would become invalid. So, client code should not store such a reference for future use, but should call getPieceAt() right before using the returned reference.

> This implementation of the class provides two versions of getPieceAt(), one of which returns a reference and one of which returns a const reference.

Here are the method definitions. The implementation is almost identical to the Spreadsheet class from Chapter 7. Production code would, of course, perform bounds checking in setPieceAt() and getPieceAt(). That code is omitted because it is not the point of this chapter:

```
GameBoard::GameBoard(size_t inWidth, size_t inHeight) :
    mWidth(inWidth), mHeight(inHeight)
{
    mCells = new GamePiece* [mWidth];
    for (size_t i = 0; i < mWidth; i++) {
        mCells[i] = new GamePiece[mHeight];
    }
}

GameBoard::GameBoard(const GameBoard& src)
    copyFrom(src);

GameBoard::~GameBoard()
{
    // Free the old memory
    for (size_t i = 0; i < mWidth; i++) {
        delete [] mCells[i];
    }
    delete [] mCells;
    mCells = nullptr;
}

void GameBoard::copyFrom(const GameBoard& src)
{
    mWidth = src.mWidth;
    mHeight = src.mHeight;
    mCells = new GamePiece* [mWidth];
    for (size_t i = 0; i < mWidth; i++) {
        mCells[i] = new GamePiece[mHeight];
    }
    for (size_t i = 0; i < mWidth; i++) {
        for (size_t j = 0; j < mHeight; j++) {
            mCells[i][j] = src.mCells[i][j];
        }
    }
}

GameBoard& GameBoard::operator=(const GameBoard& rhs)
{
    // Check for self-assignment
    if (this == &rhs) {
        return *this;
    }

    // Free the old memory
    for (size_t i = 0; i < mWidth; i++) {
        delete [] mCells[i];
    }
```
