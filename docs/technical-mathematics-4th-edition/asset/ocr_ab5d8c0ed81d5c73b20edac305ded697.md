+   5. [[8, -6], [-6, 4]]
+   6. [[12, 9], [-9, -7]]
+   7. [[15, 10], [4, 3]]
+   8. [[15, 10], [3, 4]]
+   9. [[0, -3, 0], [1, 0, 0], [0, 0, 4]]
+   10. [[1, 0, 0], [0, 4, 0], [0, 0, 2]]
+   11. [[1, 2, 6], [0, 0, 2], [-3, -6, -9]]
+   12. [[4, 5, 1], [1, 0, 1], [4, 5, 1]]
+   13. [[8, 7, -1], [-5, -5, 1], [-4, -4, 1]]
+   14. [[1, 2, 3], [2, 5, 7], [1, 1, 1]]
+   15. [[3, -1, 0], [-6, 2, 0], [1, 0, 5]]
+   16. [[1, -1, 1], [7, -8, 5], [-4, 5, -3]]
+   17. [[2, 0, 0], [2, 2, 0], [2, 2, 2]]
+   18. [[3, 1, -1], [1, -2, 0], [0, 3, 1]]
+   19. [[1, -1, 1], [0, 2, -1], [2, 3, 0]]
+   20. [[1, 2, -1], [2, -2, 1], [6, -4, 3]]

# Solve Exercise 21.

21. Check your answers to 1–20 by multiplying the given matrix and its inverse. Remember, if the matrix in the problem is called A and your answer A⁻¹, then AA⁻¹ = I.

# [ IN YOUR WORDS ]

+   22. Not all matrices have an inverse. List the conditions that will tell you if a matrix is not invertible.

+   23. If your calculator can work with complex numbers,
+   (a) describe how to find the inverse of the matrix
+   A = [[i, 4 + 3i], [3, 2 - 2i]], and (b) compute A⁻¹.

# 19.4 MATRICES AND LINEAR EQUATIONS

Earlier in this chapter, we said that a system of equations could be represented by matrices. For example, the system
{2x + 3y = 5
3x + 5y = 9}
would be represented by three matrices A, X, and K, where AX = K. To do this, let A be the matrix formed by the coefficients of the variables, let X be a column vector of the variables, and let K be a column vector of the constants. Thus, for this system, we have

```
A = [2 3; 3 5]   X = [x; y]   K = [5; 9]
```