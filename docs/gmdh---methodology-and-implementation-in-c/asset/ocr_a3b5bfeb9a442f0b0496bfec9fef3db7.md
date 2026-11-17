Step 9: Build solution (Build/"Build solution").

Step 10: Press Debug/"Start debugging". No assert errors should appear.

If you perform the above steps then you will run all tests that are called from the main function in testrun.cpp.

# 3.4 Example

The sources also contain examples of our library use. In order to run the examples follow these steps:

+   Step 1: Right click on testrun.cpp in Solution explorer.
+   Step 2: Select “Remove”, confirm that you want to remove (not “Delete”)).
+   Step 3: Right click on our Solution, select Add/“Existing Item”.
+   Step 4: Choose file example.cpp.

Now you will run the example and not the tests. In the example we generated data for X using the standard C++ randomizer. In Table 3.2 below you can see the generated data X.

We calculate Y based on the following formula: x3 + x0 . x1 + x2^2 . x6 + random. We added “random” in order to simulate the real world and confuse GMDH. We made a tip monomial for the MIA GMDH with the criterion correction: x0 . x1. In the code, we ran one GMDH algorithm with the tip monomial and another without; if you run the application then you’ll see the following output:

```
MIA GMDH with no criterion correction
Criterion value: 0.0156042
Polynom: 2.03*X1 + 0.01 * X0*X2 + 8.30*X5 * X6 – 0.15*X0 *X5 * X6
MIA GMDH with criterion correction
Criterion value: 0.00581876
Polynom: 0.05 * X0* X1 – 0.00 * X0*2* X1 + 5.71 * X5 – 0.13 * X0 * X5 + 0.01 * X0 * X1 * X5 * X6 + 0.94 * X5^2 * X6
```

With the exception the console output, our program creates some files:

+   • XData.txt — text file with generated X data.
+   • YData.txt — text file with originally generated and calculated Y data.
+   • plot.bmp — binary bitmap file generated based on information from Ydata.txt, which helps to compare the obtained results.
+   • polynomials.txt — text file with information about the obtained polynomials. It contains the same information as shown on the console.