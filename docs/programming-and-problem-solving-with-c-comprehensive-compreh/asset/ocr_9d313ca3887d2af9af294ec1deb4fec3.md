moon's face that appears illuminated, and that outputs the surface area of that portion of the moon. The formula for the surface area of a segment of a sphere is $S = 2R^2\theta$ where $R$ is the radius of the sphere (the moon's radius is 1738.3 km) and $\theta$ is the angle of the wedge in radians. There are $2\pi$ radians in a circle, so the hemisphere of the moon that we see accounts for at most $\pi$ radians. Thus, if the user enters 100% (full moon), the angle of the wedge is $\pi$ and the formula can be evaluated as follows: $S = 2 \times 1738.3^2 \times 3.14159 = 18985818.672$ square kilometers

If the user enters 50% (first or last quarter), then the angle of the wedge is $\pi \times 0.5$, and so on. Be sure to use proper formatting and appropriate comments in your code. Provide appropriate prompts to the user. The output should be labeled clearly and formatted neatly (limit the decimal precision to three places as in the example above).

# Case Study Follow-Up

+   1. Replace Clara Jones Jacobey's information with your own name as input to the Format Names program.
+   
+   2. Change this program so that the Social Security number is written on a line by itself with the various name formats indented five spaces on the next four lines.
+   
+   3. Change the program so that the name of the input file name is read from the keyboard.
+   
+   4. Change the program so that the names of both the input file and the output file are read from the keyboard.
+   
+   5. Rewrite the Mortgage program, prompting for and reading the variables from the keyboard.

1. C++ provides a second means to declare a file variable and associate a file name with it, all in one statement. You can instead write `ifstream inData("loan.in");`
`ofstream outData("loan.out");`

These statements are examples of what C++ calls parameterized constructors. This term is related to the objectoriented aspect of C++, which we explore in Chapter 12. Until then, we continue to declare and open files in separate statements.