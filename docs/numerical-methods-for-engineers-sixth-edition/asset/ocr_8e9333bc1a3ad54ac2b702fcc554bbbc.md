This result is based on the spectral, or ||A||2, norm discussed in Box 10.2. Note that it is of the same order of magnitude as the condition number = 451.2 based on the row-sum norm in Example 10.3. Both results imply that between 2 and 3 digits of precision could be lost.

Now we can solve the system of equations in two different ways. The most direct and efficient way is to employ backslash, or “left division:”

```
>> X=A\B

X =

 1.0000
 1.0000
 1.0000
```

For cases such as ours, MATLAB uses Gauss elimination to solve such systems. As an alternative, we can implement Eq. (PT3.6) directly, as in

```
>> X=inv(A) * B

X =

 1.0000
 1.0000
 1.0000
```

This approach actually determines the matrix inverse first and then performs the matrix multiplication. Hence, it is more time consuming than using the backslash approach.

# 11.3.3 Mathcad

Mathcad contains many special functions that manipulate vectors and matrices. These include common operations such as the dot product, matrix transpose, matrix addition, and matrix multiplication. In addition, it allows calculation of the matrix inverse, determinant, trace, various types of norms, and condition numbers based on different norms. It also has several functions that decompose matrices.

Systems of linear equations can be solved in two ways by Mathcad. First, it is possible to use matrix inversion and subsequent multiplication by the right-hand side as discussed in Chap. 10. In addition, Mathcad has a special function called Isolve(A,b) that is specifically designed to solve linear equations. You can use other built-in functions to evaluate the condition of A to determine if A is nearly singular and thus possibly subject to round-off errors.

As an example, let's use Isolve to solve a system of linear equations. As shown in Fig. 11.8, the first step is to enter the coefficients of the A matrix using the definition symbol and the Insert/Matrix pull down menu. This gives a box that allows you to specify the dimensions of the matrix. For our case, we will select a dimension of 4×4, and Mathcad places a blank 4-by-4-size matrix on screen. Now, simply click the appropriate cell