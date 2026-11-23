In fact, the underlying implementation of the square root calculation could change between releases of the library, and as long as the interface stays the same, your function call will still work.

The principle of abstraction extends to classes as well. As introduced in Chapter 1, the vector class can be used as a dynamic array; you can add and remove as many elements as you want.

For example:

```
vector<int> myVector;
myVector.push_back(33);
myVector.push_back(44);
```

You use the documented interface of the vector class to add the elements 33 and 44 to myVector. However, you don't need to understand how the vector class manages its memory internally. You need to know only the public interface. The underlying implementation of vector is free to change, as long as the exposed behavior and interface remain the same.

# Incorporating Abstraction in Your Design

You should design functions and classes so that you and other programmers can use them without knowing, or relying on, the underlying implementations. To see the difference between a design that exposes the implementation and one that hides it behind an interface, consider the chess program again. You might want to implement the chessboard with a two-dimensional array of pointers to ChessPiece objects. You could declare and use the board like this:

```
ChessPiece* chessBoard[8] {}; // Zero-initialized array.
...
chessBoard[0][0] = new Rook();
```

However, that approach utterly fails to use the concept of abstraction. Every programmer who uses the chessboard knows that it is implemented as a two-dimensional array. Changing that implementation to something else, such as a one-dimensional flattened vector of size 64, would be difficult, because you would need to change every use of the board in the entire program. Everyone using the chessboard also has to properly take care of memory management. There is no separation of interface from implementation.

A better approach is to model the chessboard as a class. You could then expose an interface that hides the underlying implementation details. Here is an example of the beginnings of a ChessBoard class:

```
class ChessBoard
{
public:
    void setPieceAt(std::size_t x, std::size_t y, ChessPiece* piece);
    ChessPiece* getPieceAt(std::size_t x, std::size_t y) const;
    bool isEmpty(std::size_t x, std::size_t y) const;
    // ...
private:
    // Private implementation details...
};
```

Note that this interface makes no commitment to any underlying implementation. The ChessBoard class could use a two-dimensional array, but the interface does not require it. Changing the implementation does not require changing the interface. Furthermore, the implementation can provide additional functionality, such as bounds checking. This is possible only by strictly adhering to the following rule.