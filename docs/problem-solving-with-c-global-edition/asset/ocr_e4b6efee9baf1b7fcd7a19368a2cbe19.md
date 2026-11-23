exactly the same as the first line in Display 1.8. In particular, be sure that the first line begins at the left-hand end of the line with no space before or after the # symbol. Also, be certain to add the symbol \n to the last output statement in your program. For example, the last output statement might be
cout << "This is the end of the program.\n";
(Some systems require that final \n, and your system may be one of these.)

+   2. Write a program that prints out "C S !" in large block letters inside a border of *'s followed by two blank lines then the message Computer Science is Cool Stuff. The output should look as follows:

```
*************************************************************
C C C   S S S S   !!
C       S         !!
C       S         !!
C       S S S S   !!
C       S         !!
C       S         !!
C C C   S S S S   00
*************************************************************
Computer Science is Cool Stuff!!!
```

+   3. Write a program that allows the user to enter a number of quarters, dimes, and nickels and then outputs the monetary value of the coins in cents. For example, if the user enters 2 for the number of quarters, 3 for the number of dimes, and 1 for the number of nickels, then the program should output that the coins are worth 85 cents.

+   4. Write a program that calculates the pressure of water in a container. The program should allow the user to enter the mass, depth, and the volume of water in the container. Assume that there is a constant acceleration of 32 feet per second due to gravity. Use the equation:
+   pressure = mass of water x depth of water x acceleration / volume
+   You should first compute the product and then divide the result by volume (The reason for this will be discussed later in the book).