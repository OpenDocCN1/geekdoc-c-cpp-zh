
- You can improve loop performance by making sure the loop does not include unnecessary operations or statements.

- You can use while, for, and do...while statements in the same ways in console and GUI programs. However, event-driven programs sometimes require fewer coded loops than console applications because some events are determined by the user's actions when the program is running, rather than by the programmer's coding beforehand.

## Key Terms

A loop is a structure that allows repeated execution of a block of statements.

A loop body is the block of statements executed in a loop.

An iteration is one execution of any loop.

A while loop executes a body of statements continuously while a test condition continues to be true; it uses the keyword while.

An infinite loop is one that (theoretically) never ends.

A loop control variable determines whether loop execution will continue.

An empty body has no statements in it.

Incrementing a variable means adding a value to it. (Specifically, the term often means to add 1 to a variable.)

Decrementing a variable means subtracting a value from it. (Specifically, the term often means to subtract 1 from a variable.)

In a definite loop, the number of iterations is predetermined.

A counted loop is a definite loop.

In an indefinite loop, the number of iterations is not predetermined.

A sentinel value is one that a user must supply to stop a loop.

A for loop contains the starting value for the loop control variable, the test condition that controls loop entry, and the expression that alters the loop control variable, all in one statement.

A step value is the amount by which a loop control variable is altered, especially in a for loop.

Out of scope describes a program component that is not usable because it has ceased to exist.

The **do loop** checks the loop-controlling Boolean expression at the bottom of the loop after one repetition has occurred.

In a **pretest loop**, the loop control variable is tested before the loop body executes.

In a **posttest loop**, the loop control variable is tested after the loop body executes.

An **inner loop** is the loop in a pair of nested loops that is entirely contained within another loop.

An **outer loop** is the loop in a pair of nested loops that contains another loop.

**Accumulated totals** are computed by adding values one at a time in a loop.

**Garbage** is a term used to describe an unknown memory value.

**Jump statements** cause program logic to “jump” out of the normal flow in a control structure. Jump statements include **break** and **continue**.

## Review Questions

- 1. A structure that allows repeated execution of a block of statements is a(n) ________.
  - a. selection
  - b. loop
  - c. sequence
  - d. array

- 2. The body of a while loop can consist of ________.
  - a. a single statement
  - b. a block of statements within curly braces
  - c. either a or b
  - d. neither a nor b

- 3. A loop that never ends is called a(n) ________ loop.
  - a. while
  - b. for
  - c. counted
  - d. infinite

- 4. Which of the following is not required of a loop control variable in a correctly working loop?
  - a. It is initialized before the loop starts.
  - b. It is tested.
  - c. It is reset to its initial value before the loop ends.
  - d. It is altered in the loop body.

- 5. A while loop with an empty body contains no ________.
  - a. loop control variable
  - b. statements
  - c. curly braces
  - d. test within the parentheses of the while statement

- 6. A loop for which you do not know the number of iterations is a(n) ________.
  - a. definite loop
  - b. indefinite loop
  - c. counted loop
  - d. for loop

- 7. What is the major advantage of using a for loop instead of a while loop?
  - a. With a for loop, it is impossible to create an infinite loop.
  - b. It is the only way to achieve an indefinite loop.
  - c. Unlike with a while loop, the execution of multiple statements can depend on the test condition.
  - d. The loop control variable is initialized, tested, and altered all in one place.

- 8. A for loop statement must contain ________.
  - a. two semicolons
  - b. three commas
  - c. four dots
  - d. five pipes

- 9. In a `for` statement, the section before the first semicolon executes _______.
  - a. once
  - b. once prior to each loop iteration
  - c. once after each loop iteration
  - d. one less time than the initial loop control variable value

- 10. The three sections of the `for` loop are most commonly used for _______ the loop control variable.
  - a. testing, outputting, and incrementing
  - b. initializing, testing, and incrementing
  - c. incrementing, selecting, and testing
  - d. initializing, converting, and outputting

- 11. Which loop is most convenient to use if the loop body must always execute at least once?
  - a. a `do` loop
  - b. a `while` loop
  - c. a `for` loop
  - d. an `if` loop

- 12. The loop control variable is checked at the bottom of which kind of loop?
  - a. a `while` loop
  - b. a `do` loop
  - c. a `for` loop
  - d. all of the above

- 13. A `for` loop is an example of a(n) _______ loop.
  - a. untested
  - b. pretest
  - c. posttest
  - d. infinite

- 14. A while loop is an example of a(n) ________ loop.
  - a. untested
  - b. pretest
  - c. posttest
  - d. infinite

- 15. When a loop is placed within another loop, the loops are said to be ________.
  - a. infinite
  - b. bubbled
  - c. nested
  - d. overlapping

- 16. What does the following code segment display?
  ```
  a = 1;
  while (a < 5);
  {
      Console.Write("{0} ", a);
      ++a;
  }
  ```
  - a. 1 2 3 4
  - b. 1
  - c. 4
  - d. nothing

- 17. What is the output of the following code segment?
  ```
  s = 1;
  while (s < 4)
  {++s;
      Console.Write(" {0}", s);
  }
  ```
  - a. 1
  - b. 4
  - c. 1 2 3 4
  - d. 2 3 4

- 18. What is the output of the following code segment?
  ```
  j = 5;
  while(j > 0)
  {
      Console.Write("{0} ", j);
      j--;
  }
  ```
  - a. 0
  - b. 5
  - c. 5 4 3 2 1
  - d. 5 4 3 2 1 0

- 19. What does the following code segment display?
  ```
  for(f = 0; f < 3; ++f);
  Console.Write("{0} ", f);
  ```
  - a. 0
  - b. 0 1 2
  - c. 3
  - d. nothing

- 20. What does the following code segment display?
  ```
  for(t = 0; t < 3; ++t)
  Console.Write("{0} ", t);
  ```
  - a. 0
  - b. 0 1
  - c. 0 1 2
  - d. 0 1 2 3

## Exercises

- 1. Write a console-based application that allows the user to enter any number of integer values continuously (in any order) until the user enters 999. Display the sum of the values entered, not including 999. Save the file as **Sum.cs**.

- 2. Write a console-based application that asks the user to type a vowel from the keyboard. If the character entered is a vowel, display "OK"; if it is not a vowel, display an error message.

  Be sure to allow both uppercase and lowercase vowels. The program continues until the user types '!'. Save the file as GetVowel.cs.

- 3. Write a console-based application that prompts a user for an hourly pay rate. While the user enters values less than $5.65 or greater than $49.99, continue to prompt the user. Before the program ends, display the valid pay rate. Save the program as EnsureValidPayRateLoop.cs.

- 4. Three salespeople work at Sunshine Hot Tubs—Andrea, Brittany, and Eric. Write a console-based application that prompts the user for a salesperson's initial ('A', 'B', or 'E'). While the user does not type 'Z', continue by prompting for the amount of a sale the salesperson made. Calculate the salesperson's commission as 10% of the sale amount, and add the commission to a running total for that salesperson. After the user types 'Z' for an initial, display each salesperson's total commission earned. Save the file as TubSales.cs.

- 5. a. Write a console-based application that displays a multiplication table of the product of every integer from 1 through 10 multiplied by every integer from 1 through 10. Save the file as DisplayMultiplicationTable.cs.
  - b. Create a GUI application that displays the multiplication table when the user clicks a button. Save the project as DisplayMultiplicationTableGUI.

- 6. a. Write a console-based application that displays all even numbers from 2 to 100, inclusive. Save the file as EvenNums.cs.
  - b. Create a GUI application that displays all the even numbers from 2 to 100 inclusive when the user clicks a button. Save the project as EvenNumsGUI.

- 7. a. Write a console-based application that displays every integer value from 1 to 20, along with its squared value. Save the file as TableOfSquares.cs.
  - b. Create a GUI application that displays every integer from 1 to 20, along with its squared value when the user clicks a button. Save the project as TableOfSquaresGUI.
