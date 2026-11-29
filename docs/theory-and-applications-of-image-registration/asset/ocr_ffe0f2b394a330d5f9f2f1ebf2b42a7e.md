where $r_0 - \delta r \le r < r_0 + \delta r$ and $0 \le \theta < 2\pi$ is invariant to image rotation because it is independent of parameter $\theta$.

Letting $s_{uv}=|F(u,v)|^2$ and $p_{uv}=s_{uv}/\sum_u\sum_v s_{uv}$, entropy within the frequency domain can be calculated from [24]

$$P_2=-\sum_u\sum_v p_{uv}\log p_{uv} \qquad (5.42)$$

$P_2$ can be used as a rotationally invariant feature and made a part of a rotationally invariant descriptor.

# 5.3.4.5 Differential Features

Letting $\bar{f}(x,y)$ represent a Gaussian filtered intensity at $(x,y)$ in image $f$, and denoting the derivatives of the smoothed image in $x$ and $y$ directions at $(x,y)$ by $\bar{f}_x(x,y)$ and $\bar{f}_y(x,y)$, respectively, and second derivatives at $(x,y)$ by $\bar{f}_{xx}(x,y)$, $\bar{f}_{xy}(x,y)$, and $\bar{f}_{yy}(x,y)$, the following measures represent rotationally invariant features at $(x,y)$ [25]:

$$D_1(x,y)=\bar{f}(x,y). \qquad (5.43)$$

$$D_2(x,y)=\left(\bar{f}_x^2(x,y)+\bar{f}_y^2(x,y)\right)^{1/2}. \qquad (5.44)$$

$$D_3(x,y)=\bar{f}_{xx}(x,y)+\bar{f}_{yy}(x,y). \qquad (5.45)$$

$$D_4(x,y)=\left\{2\left[\bar{f}_x(x,y)\bar{f}_y(x,y)\bar{f}_{xy}(x,y)-\bar{f}_x^2(x,y)\bar{f}_{yy}(x,y)-\bar{f}_y^2(x,y)\bar{f}_{xx}(x,y)\right]\right\}/\left(\bar{f}_x^2(x,y)+\bar{f}_y^2(x,y)\right)^{3/2}. \qquad (5.46)$$

$$D_5(x,y)=\left\{\bar{f}_x(x,y)\bar{f}_y(x,y)\left(\bar{f}_{yy}(x,y)-\bar{f}_{xx}(x,y)\right)+\bar{f}_{xy}(x,y)\left(\bar{f}_x^2(x,y)-\bar{f}_y^2(x,y)\right)\right\}/\left(\bar{f}_x^2(x,y)+\bar{f}_y^2(x,y)\right)^{3/2}. \qquad (5.47)$$

Features $D_1$–$D_5$ are called smoothed intensity, gradient magnitude, Laplacian, isophote curvature, and flowline curvature of smoothed intensity, respectively [25]. After image smoothing, the intensity derivatives of various degrees are obtained by convolving Gaussian derivatives of various degrees with an image, combining both image smoothing and intensity derivative into one operation. By changing the standard deviation of the Gaussian smoother, derivatives of an image at various resolutions can be obtained, creating derivative-based features at different resolutions.

# 5.3.4.6 Spatial Domain Features

Features can also be calculated from the raw image intensities. These include [26]: