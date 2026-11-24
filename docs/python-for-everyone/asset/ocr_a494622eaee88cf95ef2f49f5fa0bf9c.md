+   R3.5 Suppose x and y are variables each of which contains a number. Write a code fragment that sets y to x if x is positive and to 0 otherwise.

+   R3.6 Suppose x and y are variables each of which contains a number. Write a code fragment that sets y to the absolute value of x without calling the abs function. Use an if statement.

+   R3.7 Explain why it is more difficult to compare floating-point numbers than integers. Write Python code to test whether an integer n equals 10 and whether a floating-point number x is approximately equal to 10.

+   R3.8 It is easy to confuse the = and == operators. Write a test program containing the statement
+   if floor = 13
+   What error message do you get? Write another test program containing the statement
+   count == 0
+   What happens when you run the program?

+   R3.9 Each square on a chess board can be described by a letter and number, such as g5 in this example:

![](bbox=[0.45, 0.43, 0.75, 0.59])

The following pseudocode describes an algorithm that determines whether a square with a given letter and number is dark (black) or light (white).

```
If the letter is an a, c, e, or g
  If the number is odd
    color = "black"
  Else
    color = "white"
Else
  If the number is even
    color = "black"
  Else
    color = "white"
```

Using the procedure in Programming Tip 3.2, trace this pseudocode with input g5.

+   R3.10 Give a set of four test cases for the algorithm of Exercise R3.9 that covers all branches.

+   R3.11 In a scheduling program, we want to check whether two appointments overlap. For simplicity, appointments start at a full hour, and we use military time (with