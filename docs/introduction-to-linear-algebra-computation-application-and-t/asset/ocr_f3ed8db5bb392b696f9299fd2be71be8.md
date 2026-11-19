$$ B = ([1, 0, 0], [1, 1, 0], [1, 1, 1]). $$

We compute $[v]_B$ where $v = [1, 2, -3]$. In other words, we want to find scalars $a,b,c$ such that

$$ [1, 2, -3] = a[1, 0, 0] + b[1, 1, 0] + c[1, 1, 1]. $$

*Combining the righthand side yields*

$$ [1, 2, -3] = [a + b + c, b + c, c]. $$

*Equating coordinates gives*

$$ \left\{ \begin{aligned} a + b + c &= 1 \\ b + c &= 2 \\ c &= -3 \end{aligned} \right. $$

Thus, finding coordinates reduces to solving a system of linear equations (as was stressed to the reader, many computations in this text reduce to a linear system of equations). We switch to the augmented matrix.

$$ \begin{bmatrix} 1 & 1 & 1 & | & 1 \\ 0 & 1 & 1 & | & 2 \\ 0 & 0 & 1 & | & -3 \end{bmatrix} \text{ which reduces to } \begin{bmatrix} 1 & 0 & 0 & | & -1 \\ 0 & 1 & 0 & | & 5 \\ 0 & 0 & 1 & | & -3 \end{bmatrix}. $$

Therefore, $a = -1, b = 5, c = -3$ and so $[1, 2, -3]_B = [-1, 5, -3]$. One can leave out the extra square brackets and simply write $[1, 2, -3]_B = [-1, 5, -3]$.

As usual, we can shortcut some of this work. Notice in the example above, we could have immediately formed an augmented matrix where the columns on the left of the bar are the elements of the ordered basis (which must be listed in their proper order) and the column on the right of the bar is the vector for which we wish to find the coordinates.

It will be useful to introduce some additional notation. The ordered basis $ST$ will represent the **standard** ordered basis. For instance, the standard ordered basis for $\mathbb{R}^3$ is $ST = (\vec{i}, \vec{j}, \vec{k})$. Notice that in the example above, $[1, 2, -3]_{ST} = [1, 2, -3]$. In other words, there is no difference between a vector in $\mathbb{R}^n$ and its coordinates with respect to the standard ordered basis for $\mathbb{R}^n$. Refer to the previous section for the other standard bases.