This is the longest program that you have seen so far and there are a few things to notice:

+   - The indentation shows at all times which statements are controlled by which control statements.
+   - There are often loops within loops and conditional statements within other conditional statements and loops. The indentation helps to keep track of which statements are controlled by which other statements.
+   - There are sometimes many statements enclosed between one set of braces. Where the closing brace is a long way away from the corresponding opening brace, a brief comment has been added to emphasise what the brace is ending.
+   - The calculator itself has been modeled as an object, so the main method is only two lines long! The calculator is first created, and then told to run. This is quite a common form for Java programs.

This is a lengthy program containing most of the Java that you have met so far. Take some time to go through it and make sure you understand what's going on.

![](bbox=[0.25, 0.42, 0.75, 0.6])

# 15.1 Write a program that will print a triangle made up of stars, as follows:

```
*
**
***
****
*****
```

The number of stars in the final line should be provided by the user in answer to a suitable prompt. The program should ensure that the provided value is at least one and should allow the user to re-enter the value if an error is made.

Your program should use a simple class, Triangle, that has one integer attribute to represent the height and a simple method to display the triangle.

# 15.2 Write a similar program (using a similar class) that prints a square made up of stars:

```
****************
****************
****************
****************
****************
```