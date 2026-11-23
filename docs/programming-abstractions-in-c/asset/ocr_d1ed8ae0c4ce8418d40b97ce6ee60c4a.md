There are several strategies you can adopt to fix this problem. One strategy is to make the `nTaken` variable public or, equivalently, to replace the `class` definition by a traditional C-style `struct`. That strategy, however, violates the principle of encapsulation by making the details of the `Move` class available to the entire program. A second approach is to define getter and setter methods in the style of the classes introduced in Chapter 6. That approach follows the style of modern object-oriented programming at the cost of making the `Move` class harder to use. That extra complexity seems unwarranted for a class whose only client is likely to be the class that implements the game. A third strategy—and the one used in this text—is to have the `Move` class declare the game class as a friend.

Once you have a `Move` class, it is possible to define a few additional helper methods that allow you to rewrite the `play` method like this:

```
void play() {
    initGame();
    while (!isGameOver()) {
        displayGame();
        if (getCurrentPlayerType() == HUMAN) {
            makeMove(getUserMove());
        } else {
            Move move = getComputerMove();
            displayMove(move);
            makeMove(move);
        }
    }
    announceResult();
}
```

The most important thing to notice about the implementation of the `play` method is that the code gives no indication about what game is being played. It might be Nim, but it could just as easily be tic-tac-toe (which you'll have a chance to implement in the exercises) or some other strategy game. Every game requires its own definitions for the `Move` class, along with the various game-specific methods such as `initGame` and `makeMove`. Even so, the structure of the `play` method is general enough to work for many different two-player games.

If you compare the generalized implementation of `play` with the code in Figure 9-5, you will also notice that the code to switch turns is no longer included at this level of the implementation. In the general version of the program, it makes sense to embed this aspect of the game into the methods `initGame`, `makeMove`, and `getCurrentPlayerType`. Making this change means that the `play` method no longer refers directly to the instance variables but instead calls methods to do the job. This strategy allows more flexibility in the underlying implementation.