for node 3,

\(\Sigma F_y = 0 = -F_2 - F_3 \cos 60^\circ + F_{3,h}\) (12.7)

\(\Sigma F_v = 0 = F_3 \sin 60^\circ + F_{3,v} + V_3\) (12.8)

where \(F_{l,h}\) is the external horizontal force applied to node \(i\) (where a positive force is from left to right) and \(F_{l,v}\) is the external vertical force applied to node \(i\) (where a positive force is upward). Thus, in this problem, the 1000-lb downward force on node 1 corresponds to \(F_{1,v} = -1000\). For this case all other \(F_{i,v}\)'s and \(F_{i,h}\)'s are zero. Note that the directions of the internal forces and reactions are unknown. Proper application of Newton's laws requires only consistent assumptions regarding direction. Solutions are negative if the directions are assumed incorrectly. Also note that in this problem, the forces in all members are assumed to be in tension and act to pull adjoining nodes together. A negative solution therefore corresponds to compression. This problem can be written as the following system of six equations and six unknowns:

\begin{bmatrix}
0.866 & 0 & -0.5 & 0 & 0 & 0 \\
0.5 & 0 & 0.866 & 0 & 0 & 0 \\
-0.866 & -1 & 0 & -1 & 0 & 0 \\
-0.5 & 0 & 0 & 0 & -1 & 0 \\
0 & 1 & 0.5 & 0 & 0 & 0 \\
0 & 0 & -0.866 & 0 & 0 & -1
\end{bmatrix}
\begin{Bmatrix}
F_1 \\
F_2 \\
F_3 \\
H_2 \\
V_2 \\
V_3
\end{Bmatrix} =
\begin{Bmatrix}
0 \\
-1000 \\
0 \\
0 \\
0 \\
0
\end{Bmatrix} (12.9)

Notice that, as formulated in Eq. (12.9), partial pivoting is required to avoid division by zero diagonal elements. Employing a pivot strategy, the system can be solved using any of the elimination techniques discussed in Chap. 9 or 10. However, because this problem is an ideal case study for demonstrating the utility of the matrix inverse, the \(LU\) decomposition can be used to compute

+   \(F_1 = -500 \quad F_2 = 433 \quad F_3 = -866\)
+   \(H_2 = 0 \quad V_2 = 250 \quad V_3 = 750\)

and the matrix inverse is

\([A]^{-1} = \begin{bmatrix}
0.866 & 0.5 & 0 & 0 & 0 & 0 \\
0.25 & -0.433 & 0 & 0 & 1 & 0 \\
-0.5 & 0.866 & 0 & 0 & 0 & 0 \\
-1 & 0 & -1 & 0 & -1 & 0 \\
-0.433 & -0.25 & 0 & -1 & 0 & 0 \\
0.433 & -0.75 & 0 & 0 & 0 & -1
\end{bmatrix}\)

Now, realize that the right-hand-side vector represents the externally applied horizontal and vertical forces on each node, as in

\(\{F\}^T = [F_{1,h} \quad F_{1,v} \quad F_{2,h} \quad F_{2,v} \quad F_{3,h} \quad F_{3,v}]\) (12.10)

Because the external forces have no effect on the \(LU\) decomposition, the method need not be implemented over and over again to study the effect of different external forces on the truss. Rather, all that we have to do is perform the forward- and backward-substitution steps for each right-hand-side vector to efficiently obtain alternative solutions. For example,