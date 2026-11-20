```
return board[ x ][ y ];

}

PlayerColor getMove ()
{
    return whose_move;
}

void makeMove (int from_x, int from_y, int to_x, int to_y)
{
    // normally, we'd want some code that validates the move first
    board[ to_x ][ to_y ] = board[ from_x ][ from_y ];
    board[ from_x ][ from_y ] = EMPTY_SQUARE;
};
```

Sample Code 56: method.cpp

First, you can see that the methods are declared inside the structure. This makes it clear that the methods are supposed to be treated as a fundamental part of the structure.

Moreover, the method declarations don't take a separate argument for the ChessBoard—inside the method, all of the fields of the structure are directly available. Writing board[ x ][ y ] directly accesses the board of the structure on which the method was called. But how does the code know which instance of the structure to work on? (What if you have more than one ChessBoard?)

A call to a method looks like this:

```
ChessBoard b;
// code to initialize board
b.getMove ();
```

Calling a function associated with the structure looks almost exactly like accessing a field of the structure.

Internally, the compiler is handling the details of letting the method access the data in the structure the method was called on. Conceptually, the <variable>.<method> syntax is a shorthand for passing <variable> to <method>. Now you know why we needed this syntax in the chapter on the STL; the functions worked like these methods.

# Moving function definitions out of the structure

Having to include every function body in your structure can get really messy and make it hard to understand. Fortunately, you can split up methods into a declaration that appears inside the structure and a definition that's outside the structure. Here's an example:

```
enum ChessPiece { EMPTY_SQUARE, WHITE_PAWN /* and others */ };
enum PlayerColor { PC_WHITE, PC_BLACK };
struct ChessBoard
{
    ChessPiece board [ 8 ][ 8 ];
    PlayerColor whose_move;

    // method declarations inside the structure
}
```