# Conclusion

The use of **Manipulate** to communicate ideas is quite popular with Mathematica users, since the results can be immediately understood without the audience having to understand or even see any Wolfram Language commands. A good understanding and generous use of **Manipulate** can go a long way in explaining ideas, illustrating concepts and simulating phenomena—and all with a single command!

# Exercises

+   1. Create a **Manipulate** statement to vary \(x^2 + 1\), where \(x\) is an integer ranging from 1 to 10.
+   
+   2. Similarly to Exercise 1, create a **Manipulate** statement to produce a list of values of the form \(\{x, x^2 + 1, x^3 + 1\}\), where \(x\) is an integer ranging from 1 to 10.
+   
+   3. Create a **Manipulate** statement to show the list of \(\{x, x^2 + 1, x^3 + 1\}\) and then add a fourth element to the list that is an expression that answers whether \(x^2 > 2x + 1\). As before, use the same integer range of 1 to 10 for the variable \(x\).
+   
+   4. Use the Wolfram Language to create a plot of \(x^2 + 3x - 1\) over the domain from \(-5\) to \(5\).
+   
+   5. Use **Manipulate** to visualize the behavior of \(x^2 + 3x - 1\) when a constant \(c\) is used to multiply \(x^2\), and where \(c\) ranges from 1 to 20.
+   
+   6. When moving the slider from the example in Exercise 5, remember that Mathematica is choosing the optimal plot range as the slider is moved. Use **PlotRange** to introduce a fixed plot range of \(-5\) to \(100\).
+   
+   7. Copy the input from Exercise 6 and add a second constant \(d\) to change \(3x\) to \(3dx\), where \(d\) also ranges from 0 to 20.
+   
+   8. Copy the input from Exercise 7 and add another function so that you are visualizing both \(cx^2 + 3dx - 1\) and \(2cx^2 - dx + 3\). (Reminder: to visualize two functions on the same set of axes, place the functions in a list.)
+   
+   9. Use the **ThermometerGauge** command to create a gauge illustrating the temperature of 10 on a scale of 0 to 50.
+   
+   10. Now use **Manipulate** to create a model of the temperature \(10x\), where \(x\) can be changed from 0 to 5.