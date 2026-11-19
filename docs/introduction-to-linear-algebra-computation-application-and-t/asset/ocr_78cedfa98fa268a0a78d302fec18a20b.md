= |u|^2 - 2(u \cdot v) + |v|^2.

Equating these two observations and simplifying yields the desired result. To prove v, notice that

|u \cdot v| = ||u|||v|| \cos \theta| = |u||v|| \cos \theta| \le |u||v|.

To prove vi, notice that using v we have

|u + v|^2 = (u + v) \cdot (u + v) = u \cdot u + 2(u \cdot v) + v \cdot v = |u|^2 + 2(u \cdot v) + |v|^2 \n\le |u|^2 + 2|u||v| + |v|^2 = (|u| + |v|)^2.

Now take the square root of both sides to get the desired result.

In Theorem 1.3.iii, u/|u| is called the normalization of u. Geometrically speaking, the normalization of u is a unit vector pointing in the same direction as u.

# Example 1.4 Set u = [1, -2, 3] in R^3. The magnitude of u,

|u| = \sqrt{(1)^2 + (-2)^2 + (3)^2} = \sqrt{14},

so the normalization of u would be

\begin{bmatrix} \frac{1}{\sqrt{14}}, & \frac{-2}{\sqrt{14}}, & \frac{3}{\sqrt{14}} \end{bmatrix}.

We now introduce some new notation and terminology.

# Definition 1.6 Let u and v be vectors in R^n. The component of v along u, written

comp_u v = |v| \cos \theta,

where \theta, as usual, is the smaller angle between u and v.

Component has a geometric interpretation. There are two cases to consider: When \theta is acute and obtuse. Using basic trigonometry, one can verify that |comp_u v| corresponds to the length of the thicker line indicated in each case in Figure 1.3.

In this second case comp_u v is a negative quantity, although -comp_u v is the length of the thicker line (again, simple trigonometry can verify this). Now there is a simpler way to compute components without having to find the angle \theta. Notice that

comp_u v = |v| \cos \theta = |v| \left( \frac{u \cdot v}{|u||v|} \right) = \frac{u \cdot v}{|u|}.