
## WILEY.COM DOWNLOADS FOR THIS CHAPTER

Please note that all the code examples for this chapter are available as part of this chapter's code download on the book's website at www.wiley.com/go/proc++16e on the Download Code tab.

C++ provides language support not only for object-oriented programming but also for generic programming. As discussed in Chapter 6, “Designing for Reuse,” the goal of generic programming is to write reusable code. The fundamental tools for generic programming in C++ are templates. Although not strictly an object-oriented feature, templates can be combined with object-oriented programming for powerful results. Using existing templates, such as those provided by the Standard Library, e.g., std::vector, unique_ptr, and so on, is usually straightforward. However, many programmers consider writing their own templates to be the most difficult part of C++ and, for that reason, tend to avoid writing them. However, as a professional C++ programmer, you need to know how to write class and function templates.

This chapter provides the coding details for fulfilling the design principle of generality discussed in Chapter 6, while Chapter 26, “Advanced Templates,” delves into some of the more advanced template features.

## OVERVIEW OF TEMPLATES

The main programming unit in the procedural paradigm is the procedure or function. Functions are useful primarily because they allow you to write algorithms that are independent of specific values and can thus be reused for many different values. For example, the sqrt() function in C++ calculates the square root of a value supplied by the caller. A square root function that calculates only the square root of one number, such as the number four, would not be particularly useful. The sqrt() function is written in terms of a parameter, which is a stand-in for whatever value the caller passes. Computer scientists say that functions parameterize values.

The object-oriented programming paradigm adds the concept of objects, which group related data and behaviors, but it does not change the way functions and member functions parameterize values.

Templates take the concept of parameterization a step further to allow you to parameterize on types as well as values. Types in C++ include primitives such as int and double, as well as user-defined classes such as SpreadsheetCell and CherryTree. With templates, you can write code that is independent not only of the values it will be given, but also of the types of those values. For example, instead of writing separate stack classes to store ints, Cars, and SpreadsheetCells, you can write one stack class template definition that can be used for any of those types.

Although templates are an amazing language feature, templates in C++ can be syntactically confusing, and thus, many programmers avoid writing templates themselves. However, every professional C++ programmer needs to know how to write them, and every programmer at least needs to know how to use templates, because they are widely used by libraries, such as the C++ Standard Library.

This chapter teaches you about template support in C++ with an emphasis on the aspects that arise in the Standard Library. Along the way, you will learn about also some nifty features that you can employ in your programs aside from using the Standard Library.

## CLASS TEMPLATES

A class template defines a blueprint (= template) for a family of class definitions where the types of some of the variables, return types of member functions, and/or parameters to member functions are specified as template type parameters. Class templates are like construction blueprints. They allow the compiler to build (also known as instantiate) concrete class definitions by replacing template type parameters with concrete types.

Class templates are useful primarily for containers, or data structures, that store objects. You already used class templates earlier in this book, e.g., std::vector, unique_ptr, string, and so on. This section discusses how to write your own class templates by using a running example of a Grid container. To keep the examples reasonable in length and simple enough to illustrate specific points, different sections of the chapter add features to the Grid container that are not used in subsequent sections.

## Writing a Class Template

Suppose that you want a generic game board class that you can use as a chessboard, checkers board, tic-tac-toe board, or any other two-dimensional game board. To make it general-purpose, you should be able to store chess pieces, checkers pieces, tic-tac-toe pieces, or any type of game piece.

## Coding Without Templates

Without templates, the best approach to build a generic game board is to employ polymorphism to store generic GamePiece objects. Then, you could let the pieces for each game inherit from the GamePiece class. For example, in a chess game, ChessPiece would be a derived class of GamePiece. Through polymorphism, the GameBoard, written to store GamePieces, could also store ChessPieces. Because it should be possible to copy a GamePiece, the GameBoard needs to be able to copy GamePieces. This implementation employs polymorphism, so one solution is to add a pure virtual clone() member function to the GamePiece base class, which derived classes must implement to return a copy of a concrete GamePiece. Here is the basic GamePiece interface:

```
export class GamePiece
{
public:
    virtual ~GamePiece() = default;
    virtual std::unique_ptr<GamePiece> clone() const = 0;
};
```

GamePiece is an abstract base class. Concrete classes, such as ChessPiece, derive from it and implement the clone() member function:

```
class ChessPiece : public GamePiece
{
public:
    std::unique_ptr<GamePiece> clone() const override
    {
        // Call the copy constructor to copy this instance
        return std::make_unique<ChessPiece>(*this);
    }
};
```

A GameBoard represents a two-dimensional grid, so one option to store the GamePieces in GameBoard could be a vector of vectors of unique_ptrs. However, that's not an optimal representation of the data, as the data will be fragmented in memory. It's better to store a linearized representation of the GamePieces as a single vector of unique_ptrs. Converting a two-dimensional coordinate, say (x, y), to a one-dimensional location in the linearized representation is easily done using the formula x+y*width.

```
export class GameBoard
{
public:
    explicit GameBoard(std::size_t width = DefaultWidth,
                       std::size_t height = DefaultHeight);
    GameBoard(const GameBoard& src); // copy constructor
    virtual ~GameBoard() = default; // virtual destructor
    GameBoard& operator=(const GameBoard& rhs); // assignment operator

    // Explicitly default a move constructor and move assignment operator.
    GameBoard(GameBoard&& src) = default;
    GameBoard& operator=(GameBoard&& src) = default;

    std::unique_ptr<GamePiece>& at(std::size_t x, std::size_t y);
    const std::unique_ptr<GamePiece>& at(std::size_t x, std::size_t y) const;

    std::size_t getHeight() const { return m_height; }
    std::size_t getWidth() const { return m_width; }

    static constexpr std::size_t DefaultWidth { 10 };
    static constexpr std::size_t DefaultHeight { 10 };

    void swap(GameBoard& other) noexcept;

private:
    void verifyCoordinate(std::size_t x, std::size_t y) const;

    std::vector<std::unique_ptr<GamePiece>> m_cells;
    std::size_t m_width { 0 }, m_height { 0 };
};

export void swap(GameBoard& first, GameBoard& second) noexcept;
```

In this implementation, at() returns a reference to the game piece at a given location instead of a copy of the piece. GameBoard serves as an abstraction of a two-dimensional array, so it should provide array access semantics by returning a reference to the actual object at any location, not a copy of the object. Client code should not store a reference for future use because it might become invalid, for example when the m_cells vector needs to be resized. Instead, client code shall call at() right before using the returned reference. This follows the design philosophy of the Standard Library vector class.

> NOTE This implementation provides two versions of at(); one returns a reference-to-non-const while the other returns a reference-to-const.
