```
vector<double> solveLinearEquation(
 vector<double> b)
```

The parameter a stores {{a11, a12, a13}, {a21, a22, a23}, {a31, a32, a33}} and b stores {b1, b2, b3}. The solution for {x, y, z} is returned in a vector of three elements. The function throws a runtime_error if |A| is 0 and an invalid_argument if the size of a, a[0], a[1], a[2], and b is not 3.

Write a program that prompts the user to enter a11, a12, a13, a21, a22, a23, a31, a32, a33, b1, b2, and b3, and displays the result. If |A| is 0, report that “The equation has no solution”. The sample runs are the same as in Programming Exercise 12.24.