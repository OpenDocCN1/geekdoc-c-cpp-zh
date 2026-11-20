remainder. An iterative version of this method was part of the RationalNumber class presented in Chapter 7. In a class called DivisorCalc, define a static method called gcd that accepts two integers, num1 and num2. Create a driver to test your implementation. The recursive algorithm is defined as follows:

```
gcd (num1, num2) is num2 if num2 <= num1 and num2 divides num1
gcd (num1, num2) is gcd (num2, num1) if num1 < num2
gcd (num1, num2) is gcd (num2, num1%num2) otherwise
```

+   PP 12.3 Modify the Maze class so that it prints out the path of the final solution as it is discovered without storing it.

+   PP 12.4 Design and implement a program that traverses a 3D maze.

+   PP 12.5 Modify the TiledPictures program so that the repeated images appear in the lower-right quadrant.

+   PP 12.6 Design and implement a recursive program that solves the Non-Attacking Queens problem. That is, write a program to determine how eight queens can be positioned on an eight-by-eight chessboard so that none of them are in the same row, column, or diagonal as any other queen. There are no other chess pieces on the board.

+   PP 12.7 In the language of an alien race, all words take the form of Blurbs. A Blurb is a Whoozit followed by one or more Whatzits. A Whoozit is the character 'x' followed by zero or more 'y's. A Whatzit is a 'q' followed by either a 'z' or a 'd', followed by a Whoozit. Design and implement a recursive program that generates random Blurbs in this alien language.

+   PP 12.8 Design and implement a recursive program to determine whether a string is a valid Blurb as defined in PP12.7.

+   PP 12.9 Design and implement a recursive program to determine and print the Nth line of Pascal's Triangle, as shown below. Each interior value is the sum of the two values above it. Hint: use an array to store the values on each line.