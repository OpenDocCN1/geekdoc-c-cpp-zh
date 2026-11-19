# 9.7 EXERCISES

**Exercise 9.1** — Mary and John are going to play a game involving n pebbles placed on a board. Each player can remove one, three, or four pebbles at a time. The one who takes the last pebbles wins. Both players will win if there are one, three, or four pebbles left and it is their turn to play. If there are two pebbles left then they will lose since they can only pick up one pebble. When there are more than four pebbles Mary has decided that she will take four pebbles whenever she can, while John's strategy consists of removing only one pebble. Implement a pair of mutually recursive functions that simulate the game, and return a 1 in case John wins, and a 0 if Mary wins. Which player has adopted a better strategy in general, if 1 ≤ n ≤ 100? Consider that any player can start the game.

**Exercise 9.2** — Consider the functions A(n) and B(n) defined in (3.38) and (3.39). Show that A(n) + B(n) corresponds to the n-th Fibonacci number, without solving the recurrences. In other words, do not use (3.40) or (3.41).

**Exercise 9.3** — Determine the asymptotic order of growth of the running times of A(n) and B(n) defined in (3.38) and (3.39). In other words, obtain (3.40) and (3.41).

**Exercise 9.4** — Show that f(n), as described in (9.6), is equal to F(2n), where F is the Fibonacci function. Prove the identity by: (a) mathematical induction, and (b) solving the recurrence relation in (9.6), obtaining a formula similar to that in (3.37).

**Exercise 9.5** — Express the functions in (9.7) and (9.8) in terms of themselves (without mutual recursion).

**Exercise 9.6** — Let A(n) and B(n) denote the number of individual disk operations carried out by the procedures clockwise and counterclockwise, respectively, in Listing 9.6. Provide recursive formulas for A(n) and B(n), and express each one in terms of itself, avoiding mutual recursion. Finally, solve the recurrences and indicate their order of growth.

**Exercise 9.7** — Recall the “sideways” towers of Hanoi problem introduced in Exercise 7.4. Design mutually recursive procedures in order to move a stack of n disks from: