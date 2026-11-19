
Listing 9.11 Function that parses a term of multiplicative factors, where the first one is a parenthesized expression.

```
def inverted_term(tokens):
    if tokens == [] or tokens[0] != '(':
        raise SyntaxError('Syntax error')
    else:
        par_counter = 1
        n = len(tokens)
        i = 1
        while i < n and par_counter > 0:
            if tokens[i] == '(':
                par_counter = par_counter + 1
            if tokens[i] == ')':
                par_counter = par_counter - 1
            i = i + 1
        if i == n:
            return parenthesized_expression(tokens)
        else:
            p = parenthesized_expression(tokens[0:i])
            t = term(tokens[i + 1:])
            if tokens[i] == '*':
                return p * t
            else:
                return p / t
```

finally multiplies or divides the previous values depending on the token at position i.

### 9.6.2.4 Function factor()

Listing 9.12 contains the code that parses a factor. If the input list contains a single token it must be numerical, and the function can return the corresponding value (line 6). If the token is not numerical then there is a syntax error in the initial expression. Finally, if the length of the input list is greater than one, the factor must be a parenthesized expression, and the method can call the corresponding function with the entire input list (line 10).

```
Listing 9.12 Function that parses a mathematical factor.
1 def factor(tokens):
2     if tokens == []:
3         raise SyntaxError('Syntax error')
4     elif len(tokens) == 1:
5         if is_number(tokens[0]):
6             return float(tokens[0])
7         else:
8             raise SyntaxError('Syntax error')
9     else:
10        return parenthesized_expression(tokens)
```

```
Listing 9.13 Function that parses a parenthesized expression.
1 def parenthesized_expression(tokens):
2     if tokens == [] or tokens[0] != '(' or tokens[-1] != ')':
3         raise SyntaxError('Syntax error')
4     else:
5         return expression(tokens[1:-1])
```

### 9.6.2.5 Function parenthesized_expression()

Listing 9.13 parses an expression enclosed in parentheses. Besides checking that the input list is not empty, the method also makes sure that the first and last tokens are left and right parenthesis symbols, respectively. If the method does not raise a syntax error exception it can proceed by evaluating the expression contained inside the parentheses (line 5), and returning the result. This method therefore calls the expression function, completing the cycle that makes all of the functions in Listing 9.14 mutually recursive.

Finally, the calculator can be executed with the code in Listing 9.14.

```
Listing 9.14 Basic code for executing the calculator program.
1 s = input('> ')
2 print(expression(tokenize_unary(s)))
```

## 9.7 EXERCISES

**Exercise 9.1** — Mary and John are going to play a game involving n pebbles placed on a board. Each player can remove one, three, or four pebbles at a time. The one who takes the last pebbles wins. Both players will win if there are one, three, or four pebbles left and it is their turn to play. If there are two pebbles left then they will lose since they can only pick up one pebble. When there are more than four pebbles Mary has decided that she will take four pebbles whenever she can, while John's strategy consists of removing only one pebble. Implement a pair of mutually recursive functions that simulate the game, and return a 1 in case John wins, and a 0 if Mary wins. Which player has adopted a better strategy in general, if 1 ≤ n ≤ 100? Consider that any player can start the game.

**Exercise 9.2** — Consider the functions A(n) and B(n) defined in (3.38) and (3.39). Show that A(n) + B(n) corresponds to the n-th Fibonacci number, without solving the recurrences. In other words, do not use (3.40) or (3.41).

**Exercise 9.3** — Determine the asymptotic order of growth of the running times of A(n) and B(n) defined in (3.38) and (3.39). In other words, obtain (3.40) and (3.41).

**Exercise 9.4** — Show that f(n), as described in (9.6), is equal to F(2n), where F is the Fibonacci function. Prove the identity by: (a) mathematical induction, and (b) solving the recurrence relation in (9.6), obtaining a formula similar to that in (3.37).

**Exercise 9.5** — Express the functions in (9.7) and (9.8) in terms of themselves (without mutual recursion).

**Exercise 9.6** — Let A(n) and B(n) denote the number of individual disk operations carried out by the procedures clockwise and counterclockwise, respectively, in Listing 9.6. Provide recursive formulas for A(n) and B(n), and express each one in terms of itself, avoiding mutual recursion. Finally, solve the recurrences and indicate their order of growth.

**Exercise 9.7** — Recall the “sideways” towers of Hanoi problem introduced in Exercise 7.4. Design mutually recursive procedures in order to move a stack of n disks from:

- a) the left or right rod to the middle rod,
- b) the middle rod to the left or right rod.

Describe functions that determine the number of individual disk moves that the procedures carry out when moving a stack of n disks.

![](img/b600ed831cda07dfedb629b85747f559_329_0.png)

Figure 9.18 Rules of the Spin-out® brainteaser challenge.

**Exercise 9.8** — The following problem is known as the Spin-out® brainteaser challenge. We will use the illustrations in Figure 9.18 to explain the problem. Initially, there are n pieces (seven in the example) that appear contiguously along a rod, and inside a container that has a narrow opening on its right side. The pieces can appear in two orientations: either vertically, pointing upwards, as in (a); or horizontally, pointing towards the left, as in (b). The goal of the problem is to rotate the pieces from the initial “locked” configuration in (a), to the “unlocked” pattern in (b), where it would be possible to extract the rod and its pieces. Observe that a piece in a vertical orientation would hit the walls of the container, preventing the extraction of the rod. Only one of the pieces can be rotated at a time, from a vertical to a horizontal position, or vice versa. Furthermore, they can only be turned in the “rotation spot,” which is the shaded circle in the illustrations. In (c), the fourth piece can be rotated in order to place it horizontally. In addition, observe that the walls of the container impede moving the rod any further to the right, since the piece to the right of the rotation circle is in a vertical position. Furthermore, while we can always turn the first piece, we can only rotate another if the one to its right is in a vertical position, as in (c). Thus, in (d), we cannot turn the fourth piece.

Implement two mutually recursive procedures in order to indicate the sequence of pieces that must be turned in order to “unlock” the rod, arriving at the configuration in (b), when starting from the layout in (a), for n pieces. Hint: use one procedure that “unlocks” the first n pieces of a rod, and another that “locks” them, where the goal would be the opposite: to reach (a) when starting from (b). Finally, specify a function that determines the number of turns needed to unlock a rod of n pieces.

## Program Execution

> You don't really understand something if you only understand it one way.
> — Marvin Minsky

PREVIOUS chapters have shown how to think and design programs recursively, by analyzing a wide variety of computational problems and the main types of recursion. The algorithms followed the declarative programming paradigm, which focuses on *what* programs compute from a high-level point of view. Instead, this chapter examines recursive programs from a low-level perspective, illustrating *how* they work, by showing the order in which instructions are carried out (i.e., the control flow).

The chapter describes several representations of the thought process regarding how recursive programs work, some of which are known as “mental models” of recursion. It introduces recursion trees, which are popular graphical representations of the sequence of calls carried out by recursive programs. Among their benefits, they are useful for debugging, help evaluate functions, allow us to visualize the computational (time and space) complexity of a recursive program, and can characterize the types of recursion covered so far. In addition, the chapter covers their relationship with the program stack, which is a data structure that programs use to implement general subroutine (i.e., method) calls.

The chapter ends with a brief introduction to memoization, which is a strategy for reducing the time complexity of recursive methods by storing results of potentially expensive calls. Memoization is closely related to dynamic programming, which is an important algorithm design technique.
