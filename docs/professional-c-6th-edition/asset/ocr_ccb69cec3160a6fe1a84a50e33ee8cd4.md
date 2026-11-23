| SUBSYSTEM | CLASSES | DATA STRUCTURES | ALGORITHMS | PATTERNS |
|---|---|---|---|---|
| ChessBoard | ChessBoard class | ChessBoard object stores a two-dimensional 8x8 grid containing up to 32 ChessPieces. | Checks for a win or tie after each move. | None |
| ChessBoardView | ChessBoardView abstract base class Concrete derived classes ChessBoardViewConsole, ChessBoardViewGUI2D, and so on | Stores information on how to draw a chessboard. | Draws a chessboard. | Observer |
| ChessPiece | ChessPiece abstract base class Rook, Bishop, Knight, King, Pawn, and Queen derived classes | Each piece stores its location on the chessboard. | Checks for a legal move by querying the chessboard for pieces at various locations. | None |
| ChessPieceView | ChessPieceView abstract base class Derived classes RookView, BishopView, and so on, and concrete derived classes RookViewConsole, RookViewGUI2D, and so on | Stores information on how to draw a chess piece. | Draws a chess piece. | Observer |
| Player | Player abstract base class Concrete derived classes PlayerConsole, PlayerGUI2D, and so on | None. | Prompts the user for a move, checks if the move is legal, and moves the piece. | Mediator |