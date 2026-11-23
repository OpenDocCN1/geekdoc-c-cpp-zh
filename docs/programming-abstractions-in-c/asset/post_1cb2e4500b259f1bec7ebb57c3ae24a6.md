
It turns out that a knight can visit all 64 squares on a chessboard without ever moving to the same square twice. A path for the knight that moves through all the squares without repeating a square is called a *knight's tour*. One such tour is shown in the following diagram, in which the numbers in the squares indicate the order in which they were visited:

| 52 | 47 | 56 | 45 | 54 | 5 | 22 | 13 |
|---|---|---|---|---|---|---|---|
| 57 | 44 | 53 | 4 | 23 | 14 | 25 | 6 |
| 48 | 51 | 46 | 55 | 26 | 21 | 12 | 15 |
| 43 | 58 | 3 | 50 | 41 | 24 | 7 | 20 |
| 36 | 49 | 42 | 27 | 62 | 11 | 16 | 29 |
| 59 | 2 | 37 | 40 | 33 | 28 | 19 | 8 |
| 38 | 35 | 32 | 61 | 10 | 63 | 30 | 17 |
| 1 | 60 | 39 | 34 | 31 | 18 | 9 | 64 |

Write a program that uses backtracking recursion to find a knight's tour.

- 7. In the 1960s, a puzzle called *Instant Insanity* was popular for some years before it faded from view. The puzzle consisted of four cubes whose faces were each painted with one of the colors red, blue, green, and white, represented in the rest of this problem by their initial letter. The goal of the puzzle was to arrange the cubes into a line so that if you looked at the line from any of its edges, you would see no duplicated colors.

Cubes are hard to draw in two dimensions, but the following diagram shows what the cubes would look like if you unfolded them and placed them flat on the page:

![](img/0b1a45d6f24e03accf8c3b950de16661_435_0.png)

Write a program that uses backtracking to solve the Instant Insanity puzzle.

- 8. In theory, the recursive backtracking strategy described in this chapter should be sufficient to solve most puzzles that involve performing a sequence of moves looking for some solution. In practice, however, some of those puzzles are too complex to solve in a reasonable amount of time. One puzzle that is just at the limit of what recursive backtracking can accomplish without using some additional cleverness is the *peg solitaire* puzzle, which dates from the 17th century. Peg solitaire is usually played on a board that looks like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_436_0.png)

The black dots in the diagram are pegs, which fill the board except for the center hole. On a turn, you are allowed to jump over and remove a peg, as illustrated in the following diagram, in which the colored peg jumps into the vacant center hole and the peg in the middle is removed:

![](img/0b1a45d6f24e03accf8c3b950de16661_436_1.png)

The object of the game is to perform a series of jumps that leaves only one peg in the center hole. Write a program to solve this puzzle.

- 9. The game of dominoes is played with rectangular pieces composed of two connected squares, each of which is marked with a certain number of dots. For example, each of the following four rectangles represents a domino:

![](img/0b1a45d6f24e03accf8c3b950de16661_436_2.png)

Dominoes can be connected end-to-end to form chains, subject to the condition that two dominos can be linked together only if the numbers match. For example, you can form a chain consisting of these four dominos by connecting them in the following order:

![](img/0b1a45d6f24e03accf8c3b950de16661_437_0.png)

As in the traditional game, dominos can be rotated by 180° so that their numbers are reversed. In this chain, for example, the 1-6 and 3-4 dominos have been "turned over" so that they fit into the chain.

Suppose that you have access to a Domino class (see Chapter 6, exercise 3) that exports the methods getLeftDots and getRightDots. Given this class, write a recursive function

```
bool formsDominoChain(Vector<Domino> & dominos);
```

that returns true if it is possible to build a chain consisting of every domino in the vector.

- 10. Suppose that you have been assigned the job of buying the plumbing pipes for a construction project. Your foreman gives you a list of the varying lengths of pipe needed, but the distributor sells stock pipe only in one fixed size. You can, however, cut each stock pipe in any way needed. Your job is to figure out the minimum number of stock pipes required to satisfy the list of requests, thereby saving money and minimizing waste.

Your job is to write a recursive function

```
int cutStock(Vector<int> & requests, int stockLength);
```

that takes two arguments—a vector of the lengths needed and the length of stock pipe that the distributor sells—and returns the minimum number of stock pipes needed to service all requests in the vector. For example, if the vector contains {4, 3, 4, 1, 7, 8} and the stock pipe length is 10, you can purchase three stock pipes and divide them as follows:

- Pipe 1: 4, 4, 1
- Pipe 2: 3, 7
- Pipe 3: 8

Doing so leaves you with two small remnants left over. There are other possible arrangements that also fit into three stock pipes, but it cannot be done with fewer.

- 11. Most operating systems and many applications that allow users to work with files support wildcard patterns, in which special characters are used to create filenames that can match many different files. The most common special characters used in wildcard matching are ?, which matches any single character, and *, which matches any sequence of characters. Other characters in a filename pattern must match the corresponding character in a filename. For example, the pattern *.* matches any filename that contains a period, such as EnglishWords.dat or HelloWorld.cpp, but would not match filenames that do not contain a period. Similarly, the pattern test.? matches any filename that consists of the name test, a period, and a single character; thus, test.? matches test.h but not test.cpp. These patterns can be combined in any way you like. For example, the pattern ??* matches any filename containing at least two characters.

Write a function

```
bool wildcardMatch(string filename, string pattern);
```

that takes two strings, representing a filename and a wildcard pattern, and returns true if filename matches the pattern. Thus,

| wildcardMatch("US.txt", "*.*") | returns | true |
| wildcardMatch("test.", "*.*") | returns | false |
| wildcardMatch("test.h", "test.?") | returns | true |
| wildcardMatch("test.cpp", "test.?") | returns | false |
| wildcardMatch("x*", "???*") | returns | false |
| wildcardMatch("yy", "???*") | returns | true |
| wildcardMatch("zzz", "???*") | returns | true |

- 12. Rewrite the simple Nim game so that it uses the generalized minimax algorithm presented in Figure 9-6. Your program should not change the code for findBestMove or evaluatePosition. Your job is to come up with an appropriate definition of the Move class and the various game-specific methods so that the program still plays a perfect game of Nim.

- 13. Modify the code for the simple Nim game you wrote for exercise 11 so that it plays a different variant of Nim. In this version, the pile begins with 17 coins. On each turn, players alternate taking one, two, three, or four coins from the pile. In the simple Nim game, the coins the players took away were simply ignored; in this game, the coins go into a pile for each player. The player whose pile contains an even number of coins after the last coin is taken wins the game.

- 14. In the most common variant of Nim, the coins are not combined into a single pile but are instead arranged in three rows like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_439_0.png)

A move in this game consists of taking any number of coins, subject to the condition that all the coins must come from the same row. The player who takes the last coin loses.

Write a program that uses the minimax algorithm to play a perfect game of three-pile Nim. The starting configuration shown here is a typical one, but your program should be general enough so that you can easily change either the number of rows or the number of coins in each row.

- 15. The game of tic-tac-toe is played by two players who take turns placing Xs and Os in a 3x3 grid that looks like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_439_1.png)

The object of the game is to line up three of your own symbols in a row, horizontally, vertically, or diagonally. In the following game, for example, X has won the game by completing three in a row across the top:

![](img/0b1a45d6f24e03accf8c3b950de16661_439_2.png)

If the board fills up without anyone completing a row, the game is a draw, which is called a cat's game in tic-tac-toe.

Write a program that uses the minimax algorithm to play a perfect game of tic-tac-toe. Figure 9-8 shows a sample run against a particularly inept player.
