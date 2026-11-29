hypothesized vanishing point and the process is repeated to identify lines previously missed and recalculate a more refined location for the vanishing point. The refinement process is repeated until the number of lines contributing to the vanishing point reaches a maximum.

If a hypothesized vanishing point does not receive sufficient support from lines in an image, another pair of lines is selected and the process is repeated until either a vanishing point with sufficient support is found or the maximum number of iterations is reached. If a vanishing point is found, lines contributing to it are removed from the given lines and the process is repeated to find other possible vanishing points from the remaining lines.

Note that if the spherical region defined by $(\varphi - d\varphi, \theta - d\theta)$, $(\varphi - d\varphi, \theta + d\theta)$, $(\varphi + d\varphi, \theta - d\theta)$, and $(\varphi + d\varphi, \theta + d\theta)$ contains a part of the great circle in the $XY$ plane, the quadrilateral in the $xy$ space corresponding to it will contain points at infinity. The method is, therefore, capable of detecting vanishing points in an image appearing anywhere from the image center to infinity in all directions.

The following algorithm summarizes the steps to be followed to find the vanishing points and the lines belonging to each, thereby grouping lines in an image into subsets, each containing lines that belong to the same vanishing point.

# **Algorithm 6.4**   Searching for vanishing points in the image and Gaussian-sphere spaces

Given a set of lines, $S_1 = \{l_i = (a_i, b_i, c_i); i = 1, ..., N\}$, in an image, where $l_i$ is described by $a_i x + b_i y + c_i = 0$ and $a_i^2 + b_i^2 = 1$, this algorithm finds the vanishing points in the image. $d\varphi$ is the maximum deviation in elevation and $d\theta$ is the maximum deviation in azimuth between two points on the Gaussian sphere to consider them belonging to the same vanishing point. $S_2$ is the set of lines contributing to a vanishing point, $S_3$ is the set of candidate vanishing points obtained from the lines in $S_2$ and $n_2$ and $n_3$ are indices of $S_2$ and $S_3$. $t_m$ is the set of final vanishing points detected in the image and $n_t$ is the index of $S_4$, $t_m$ is the maximum number of iterations to be performed without finding a vanishing point before exiting the program, and $t$ counts the iterations. Finally, $q$ is the minimum number of lines required to form a detected vanishing point.

+   1. If $N < q$, exit the program. There are not sufficient lines in the image to form a vanishing point. Otherwise, create empty lists $S_2$, $S_3$, and $S_4$ and let $n_2 = 0$, $n_3 = 0$, and $n_t = 0$. Also, let $t = 0$.

+   2. Move two randomly selected lines, $l_i$ and $l_j$, from $S_1$ to $S_2$, decrement $N$ by 2, and increment $n_2$ by 2. Also, find the intersection of the two lines.

+   3. Find angular coordinates $(\varphi_p, \theta_p)$ corresponding to $(x_p, y_p)$ using Eqs. (6.62) and (6.63), and save the obtained coordinates $(\varphi_p, \theta_p)$ in $S_3$ and increment $n_3$ by 1.