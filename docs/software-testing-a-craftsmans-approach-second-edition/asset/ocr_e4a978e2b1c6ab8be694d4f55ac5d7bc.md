S2 = {<locks, stocks, barrels> : 1000 < sales <= 1800}
S3 = {<locks, stocks, barrels> : sales > 1800}

Figure 5.6 helps us get a better feel for the input space. Elements of S1 are points with integer coordinates in the pyramid near the origin. Elements of S2 are points in the “triangular slice” between the pyramid and the rest of the input space. Finally, elements of S3 are all those points in the rectangular volume that are not in S1 or in S2. All the error cases found by the strong equivalence classes of the input domain are outside of the rectangular space shown in Figure 5.6.

As was the case with the Triangle Problem, the fact that our input means that we no longer take test cases form a Cartesian product.

# 6.4.2 Output Range Equivalence Class Test Cases

| Test Case | Locks | Stocks | Barrels | Sales | Commission |
|---|---|---|---|---|---|
| OR1 | 5 | 5 | 5 | 500 | 50 |
| OR2 | 15 | 15 | 15 | 1500 | 175 |
| OR3 | 25 | 25 | 25 | 2500 | 360 |

These test cases give us some sense that we are exercising important parts of the problem. Together with the weak robust test test cases, we would have a pretty good test of the commission problem. We might want to add some boundary checking, just to make sure the transitions at sales of $1000 and $1800 are correct. This is not particularly easy because we can only choose values of Locks, Stocks, and Barrels. It happens that the constants in this example are contrived so that there are “nice” triplets.

# 6.5 Guidelines and Observations

Now that we have gone through three examples, we conclude with some observations about, and guidelines for, equivalence class testing.

+   1. Obviously, the weak forms of equivalence class testing (normal or robust) are not as comprehensive as the corresponding strong forms.
+   2. If the implementation language is strongly typed (and invalid values cause run-time errors), it makes no sense to use the robust forms.
+   3. If error conditions are a high priority, the robust forms are appropriate.
+   4. Equivalence class testing is appropriate when input data is defined in terms of intervals and sets of discrete values. This is certainly the case when system malfunctions can occur for out-of-limit variable values.
+   5. Equivalence class testing is strengthened by a hybrid approach with boundary value testing. (We can “reuse” the effort made in defining the equivalence classes.)