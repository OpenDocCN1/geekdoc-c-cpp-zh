Note that eye(n) is MATLAB's notation for the n x n identity matrix and null produces an orthonormal basis for the nullspace of the matrix.

+   3. Plot the line segment from -X to X. For this set W=[X,-X] and enter

```
plot3( W(1,:), W(2,:), W(3,:), ':r' )
```

This tells MATLAB to plot the columns of W (in red), using the first row as the x coordinates, the second row as the y coordinates, and the third row as z coordinates. MATLAB connects the columns with a line.

+   4. The plane W = X^\perp is called the "plane of rotation." It consists of all vectors Y such that X . Y = 0. Since X . Y = X^T Y, we can find an orthonormal basis for W by entering Q=null(X)' into MATLAB. The columns of Q form the basis. To see this basis, we must plot the line segment from the first column of Q to the origin and the line segment from the origin to the second column of Q. We begin by entering Z=[0;0;0], followed by

```
P=[Q(:,1), Z,Q(:,2)];
hold on; axis equal
plot3( P(1,:), P(2,:), P(3,:), ':y' )
```

From this angle, the basis elements appear neither orthogonal nor normal. To select a better viewing angle, enter view([1,3,10]). This causes us to look down toward the origin in the direction of the vector [1, 3, 10]. Now it is at least plausible that the basis is orthonormal.

+   5. We expect that multiplication by A rotates elements in P around the axis of rotation by a fixed angle. To test this, enter the following line. Explain what you see.

```
P=A*P;plot3( P(1,:), P(2,:), P(3,:), ':y' )
```

+   6. Enter the line given in Exercise 5 fifteen times and explain what you see. (Use the up arrow to avoid retyping.)

+   7. Determine the angle of the rotation in W. (Hint: Use formula (6.8), page 310.)

# 6.5 LEAST SQUARES

Suppose that you are employed by a statistical consulting firm that has been hired by a large Midwestern university to help make admissions decisions. Each applicant provides the university with three pieces of information: the score on the SAT exam, the score on the ACT exam, and a high school GPA (0-4 scale). The college wishes to know what weight to put on each of these numbers.