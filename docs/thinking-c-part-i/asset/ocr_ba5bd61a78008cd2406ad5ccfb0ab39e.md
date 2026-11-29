```
counter = 0;
do
{
    counter++;
    cout << "Hello\n";
} while (counter < 10);
```

Why have three loops that basically do the same thing? Well in fact, they do not do the same thing.

The while-loop sentence and the do-while-loop sentence are usually used with a conditional sentence inside the loop body. The conditional sentence can serve one of two purposes.

In one case, it is possible to cause a loop exit with a conditional sentence, and in the other case it is possible to skip part of the code inside the loop with a conditional sentence. Let's take a look at both of these cases.

In the Tic-Tac-Toe game, we would want to end the game when the player or the opponent has won the game. We could accomplish this with the following code.

```
while (true)
{
    ... Tic-Tac-Toe code

    if(playerWins || opponentWins) break;

    ... Rest of Tic-Tac-Toe code
}
```

The condition of the while-sentence is true, which means this loop will go on forever unless stopped somehow. Inside of the loop, the condition that stops the loop (exits the loop, is when the player wins or opponent wins the game. The special sentence "break" causes the loop to be exited with the program picking up at the statement after the loop body. Otherwise the game continues with the code after the if-sentence.