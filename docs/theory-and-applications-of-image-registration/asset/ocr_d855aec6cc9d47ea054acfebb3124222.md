By rotating points in set **p** by θ and translating them by $(t_x, t_y)$, homologous points in set **P** are obtained. Under the rigid transformation, distances between points and angles between lines remain unchanged.

If the images are taken from the same altitude of a scene at nadir view but at different zoom levels, the transformation model relating the geometries of the images is known as the *similarity transformation*:

$$X = s[x\cos(\theta)-y\sin(\theta)] + t_x, \tag{5.6}$$
$$Y = s[x\sin(\theta)+y\cos(\theta)] + t_y. \tag{5.7}$$

By rotating points in **p** by θ, then scaling them by s, and finally translating them by $(t_x, t_y)$, the homologous points in **P** are obtained. Similarity transformation does not preserve distances between points, but it preserves angles between lines.

If the images of a flat scene are obtained from off-nadir views and from afar, coordinates of homologous points in the images will be related by the *affine transformation*:

$$X = ax + by + c, \tag{5.8}$$
$$Y = dx + ey + f. \tag{5.9}$$

Under the affine transformation, angles are not preserved, but parallel lines remain parallel. The images, in addition to having translation, rotation, and scaling differences, will have shearing differences.

In affine transformation, parameters of the X-component transformation are independent of parameters of the Y-component transformation. Note that relation between images with translation, rotation, scaling, and shearing differences can be written as

$$\begin{bmatrix}1&0&t_x\\0&1&t_y\\0&0&1\end{bmatrix}\begin{bmatrix}\cos\theta&-\sin\theta&0\\\sin\theta&\cos\theta&0\\0&0&1\end{bmatrix}\begin{bmatrix}s&0&0\\0&s&0\\0&0&1\end{bmatrix}\begin{bmatrix}1&\alpha&0\\\beta&1&0\\0&0&1\end{bmatrix}\tag{5.10}$$

or

$$\begin{bmatrix}s(\cos\theta-\beta\sin\theta)&s(\alpha\cos\theta-\sin\theta)&t_x\\s(\sin\theta+\beta\cos\theta)&s(\alpha\sin\theta+\cos\theta)&t_y\\0&0&1\end{bmatrix}.\tag{5.11}$$

This shows that the components of the transformation defined by Eq. (5.11) are dependent on each other because parameters s and θ are shared by both components of the transformation.

Comparing transformation matrix (5.11) to the equations of the affine transformation given by Eqs (5.8) and (5.9), we find

$$a = s(\cos\theta-\beta\sin\theta), \tag{5.12}$$
$$b = s(\alpha\cos\theta-\sin\theta), \tag{5.13}$$