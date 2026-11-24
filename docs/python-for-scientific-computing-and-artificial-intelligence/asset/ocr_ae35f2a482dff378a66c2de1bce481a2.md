```
plt.plot(b1, w12, "k") # Neimark-Sacker boundary.
plt.rcParams["font.size"] = "20"
plt.xlim(-10,10)
plt.ylim(-10,10)
plt.xlabel("$b_1$")
plt.ylabel("$w_{12}$")
plt.show()
```

Equations (17.5) to (17.9) are required to plot Figure 17.7(b). In order to understand the stability diagram, the reader is encouraged to attempt question 17.4 in the Exercises.

# EXERCISES

17.1 Show that the ANN illustrated in Figure 17.4(a) acts as a good approximation of an XOR gate, given that, \(w_{11} = 60, w_{12} = 80, w_{21} = 60, w_{22} = 80, w_{13} = -60, w_{23} = 60, b_1 = -90, b_2 = -40\) and \(b_3 = -30\). Use the sigmoid transfer function in your program.

17.2 Edit Program_17c.py to update the weights \(w_{11}, w_{12}, w_{21}\) and \(w_{22}\), for Example 17.2.1.

17.3 Use Python to investigate an ANN for the Boston housing data which has one hidden layer. How many neurons are required in the hidden layer to minimize the errors?

17.4 Given that \(b_2 = -1, w_{11} = 1.5, w_{21} = 5, \alpha = 1\) and \(\beta = 0.1\) plot bifurcation diagrams, with feedback, for system (17.4) when:

+   (i) \(w_{12} = 3\), and \(-5 \le b_1 \le 5\);
+   (ii) \(w_{12} = -5\), and \(-5 \le b_1 \le 5\);
+   (iii) \(w_{12} = 8\), and \(-5 \le b_1 \le 5\).
+   (iv) \(b_1 = 1\), and \(-10 \le w_{12} \le 10\).

How do the results compare with the stability diagram shown in Figure 17.7(b)?

Solutions to the Exercises may be found here:

https://drstephenlynch.github.io/webpages/Solutions_Section_3.html.