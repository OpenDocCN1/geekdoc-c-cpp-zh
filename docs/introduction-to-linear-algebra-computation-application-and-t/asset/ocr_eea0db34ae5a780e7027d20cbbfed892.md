![](bbox=[0.11, 0.06, 0.89, 0.44])

Let $x_{ij}$ represent the amount of polymer shipped from origin city $i = 1, 2$ to destination city $j = 1, 2, 3$.

+   1. What is the cost function which we wish to minimize?
+   
+   2. Assuming that the amount shipped exactly meets the demand and that all that is being produced is in fact shipped, write out the constraints for this linear programming problem and solve using a computer software package.

# 2.5 ELEMENTARY MATRICES AND MATRIX EQUIVALENCE

At this point, we have attained the first goal of the chapter, namely we have presented a systematic way of solving linear systems. Indeed, Gaussian elimination is an algorithm which can be coded up in a computer and performed without the need of a doing so by hand. Many computer algebra systems have a command which puts a matrix in reduced row echelon form. With the second goal in mind, namely to develop a theorem which lists statements which are equivalent to the statement that a matrix has an inverse, we define a special class of matrices:

Definition 2.9 An elementary matrix is a matrix obtained by applying exactly one elementary row operation to the identity matrix (note that elementary matrices are necessarily square).

Example 2.19 a. An example of a $2 \times 2$ elementary matrix is $\begin{bmatrix} 1 & -2 \\ 0 & 1 \end{bmatrix}$ since