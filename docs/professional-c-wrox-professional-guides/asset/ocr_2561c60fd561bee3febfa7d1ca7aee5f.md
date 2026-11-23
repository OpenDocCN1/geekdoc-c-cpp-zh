| SUBSYSTEM | CLASSES | DATA STRUCTURES | ALGORITHMS | PATTERNS |
| :--- | :--- | :--- | :--- | :--- |
| ChessBoardView | ChessBoardView abstract superclass Concrete subclasses ChessBoardViewConsole, ChessBoardViewGUI2D ... | Stores information on how to draw a chess board | Draws a chess board | Observer |
| ChessPiece | ChessPiece abstract superclass Rook, Bishop, Knight, King, Pawn, and Queen subclasses | Each piece stores its location on the chess board. | Piece checks for legal move by querying chess board for pieces at various locations. | None |
| ChessPieceView | ChessPieceView abstract superclass Subclasses RookView, BishopView ... and concrete subclasses RookViewConsole, RookViewGUI2D ... | Stores information on how to draw a chess piece | Draws a chess piece | Observer |
| Player | Player abstract superclass Concrete subclasses PlayerConsole, PlayerGUI2D, PlayerGUI3D ... | Two player objects (black and white) | Take Turn algorithm: Prompt user for move, check if move is legal, and move piece. | Mediator |
| ErrorLogger | One ErrorLogger class | A queue of messages to log | Buffers messages and writes them to a log file | Singleton pattern to ensure only one ErrorLogger object |

This section of the design document would normally present the actual interfaces for each class, but this example will forgo that level of detail.

Designing classes and choosing data structures, algorithms, and patterns can be tricky. You should always keep in mind the rules of abstraction and reuse discussed earlier in this chapter. For abstraction, the key is to consider the interface and the implementation separately. First, specify the interface from the perspective of the user. Decide what you want the component to do. Then decide