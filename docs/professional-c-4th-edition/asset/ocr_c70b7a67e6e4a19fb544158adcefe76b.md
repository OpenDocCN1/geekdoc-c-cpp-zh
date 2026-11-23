(continued)

| SUBSYSTEM | CLASSES | DATA STRUCTURES | ALGORITHMS | PATTERNS |
|---|---|---|---|---|
| Player | Player abstract base class
Concrete derived classes
PlayerConsole, PlayerGUI2D, and so on | None | prompts the user for a move, checks if the move is legal, and makes the piece | Mediator |
| ErrorLogger | One ErrorLogger class | A queue of messages to log | Buffers messages and writes them to a log file | Dependency injection |

This section of the design document would normally present the actual interfaces for each class, but this example will forgo that level of detail.

Designing classes and choosing data structures, algorithms, and patterns can be tricky. You should always keep in mind the rules of abstraction and reuse discussed earlier in this chapter. For abstraction, the key is to consider the interface and the implementation separately. First, specify the interface from the perspective of the user. Decide what you want the component to do. Then decide how the component will do it by choosing data structures and algorithms. For reuse, familiarize yourself with standard data structures, algorithms, and patterns. Also, make sure you are aware of the Standard Library in C++, as well as any proprietary code available in your workplace.

# ## Specify Error Handling for Each Subsystem

In this design step, you delineate the error handling in each subsystem. The error handling should include both system errors, such as memory allocation failures, and user errors, such as invalid entries. You should specify whether each subsystem uses exceptions. You can again summarize this information in a table.

| SUBSYSTEM | HANDLING SYSTEM ERRORS | HANDLING USER ERRORS |
|---|---|---|
| GamePlay | Logs an error with the ErrorLogger, shows a message to the user, and gracefully shuts down the program if unable to allocate memory for ChessBoard or Players | Not applicable (no direct user interface) |
| ChessBoard ChessPiece | Logs an error with the ErrorLogger and throws an exception if unable to allocate memory | Not applicable (no direct user interface) |