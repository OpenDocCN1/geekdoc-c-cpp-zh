also kept track of whose turn it was and made sure that only the right player could take a turn at any point in time.

A Player Class. A class that is designed to translate input from the player into a board position to play on. In our particular case, this will be handling keyboard input, but it isn't a big stretch to imagine creating alternate variations of the player that can handle mouse input, a computer AI, or even receiving instructions over a network. This class will have only one method that will basically be something like: public Position GetPosition(Board currentState).

A WinChecker Class. This class has the responsibility of analyzing a board and determining if it has resulted in a win for a player or not yet. It will have a method that looks like this: public State Check(Board currentState). It will also have a public bool IsDraw(Board currentState) that returns whether the game has reached a draw. The board itself could probably technically have a method that does these things, but I elected to pull this logic out into a separate class.

A Renderer Class. This class has the responsibility of drawing the game's current state, including displaying the final results of the game when it is over. The Board class could have a method that does this too, but once again, I chose to pull it out so that I could swap the rendering mechanism (perhaps for a GUI) without affecting any other part of the code.

A Driver Program. The last piece we'll need is something that can assemble a functioning game out of all of these pieces and tie them all together to make it work. This is logic that could technically be done in yet another class, but in this particular case, I've chosen to do this in the Main method in the default Program class.

# Refactoring and Iterative Design

Having enumerated the classes that I put into my own Tic-Tac-Toe implementation, I should state that this is the final design, not the initial one. It didn't change drastically, but I did rearrange some pieces and handle things in different ways than I initially imagined.

Changing the design as you go is not only allowed, it is required. No design will survive first contact with the codebase. The act of writing code teaches you things about the solution that you hadn't considered. Always be prepared to change your code as you go.

This process of reshaping and reforming the code is called refactoring, and is a key part of software development. Your initial design will never be quite right. Plan on going through several iterations to refine your design, even though that sometimes means working on code refactoring instead of adding new features. It is just part of life as a software developer.

# The Full Solution

We now shift away from the high level design to the specifics of each type in our Tic-Tac-Toe game. Each of the following sections starts with the code I made for the piece indicated by its title. Following that is a brief description on some of the complexities as well as a bit of information on why I implemented it the way I did.

# The State Enumeration

The following is the code for the State enumeration:

```
public enum State { Undecided, X, O };
```

This enumeration is straightforward, and just lists the options available. I put Undecided first because that makes it the default value, which simplifies the board initialization later on.