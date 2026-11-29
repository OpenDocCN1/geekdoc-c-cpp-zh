where $\mathbf{p}_i = (x_i, y_i)$ and $\mathbf{P}_i = (X_i, Y_i)$, we would like to find the parameters of a transformation model with two components $f_x$ and $f_y$ that satisfy

$$\begin{aligned} X_i &\approx f_x(x_i,y_i), \quad i=1,\ldots,n.\\ Y_i &\approx f_y(x_i,y_i). \end{aligned} \tag{5.96}$$

If the components of the transformation are independent of each other, their parameters can be determined separately. In such a situation, it is assumed that

$$\{(x_i,y_i,F_i): i=1,\ldots,n\} \tag{5.97}$$

is given and we are required to find the parameters of function $f$ in such a way that

$$F_i \approx f(x_i,y_i), \quad i=1,\ldots,n. \tag{5.98}$$

By letting $F_i = X_i$, the estimated function will represent $f_x$ and by letting $F_i = Y_i$, the estimated function will represent $f_y$. If the two components of a transformation are dependent, such as the components of a projective transformation, both components should be estimated simultaneously.

Function $f$ can be considered a single-valued surface that approximates the 3-D points given in (5.97). If the points are on or near the surface to be estimated, $f$ will approximate the surface closely. However, if outliers are present so that some points fall far away from the surface to be estimated, $f$ may be quite different from the true surface. The role of a robust estimator is to find the surface/model parameters accurately, even in the presence of outliers.

When a component of the transformation is represented by a polynomial, we have

$$f = \mathbf{x}^T \mathbf{a}, \tag{5.99}$$

where $\mathbf{a} = \{a_1,\ldots,a_m\}$ are the $m$ unknown parameters of $f$ and $\mathbf{x}$ is a vector with $m$ components, each a function of $x$ and $y$. For instance, when $f$ represents a component of the affine transformation, we have

$$f = a_1 x + a_2 y + a_3, \tag{5.100}$$

so $\mathbf{x}^T = [x\ y\ 1]$ and $\mathbf{a}^T = [a_1\ a_2\ a_3]$. When $f$ represents a quadratic function, we have

$$f = a_1 x^2 + a_2 y^2 + a_3 xy + a_4 x + a_5 y + a_6, \tag{5.101}$$

so $\mathbf{x}^T = [x^2\ y^2\ xy\ x\ y\ 1]$ and $\mathbf{a}^T = [a_1\ a_2\ a_3\ a_4\ a_5\ a_6]$.

When the observations given by (5.97) are contaminated, the estimated parameters will contain errors. Substituting (5.97) into (5.99) and rewriting it to include errors at the observations, we obtain

$$F_i = \mathbf{x}_i^T \mathbf{a} + e_i; \quad i=1,\ldots,n, \tag{5.102}$$