pair at the bottom-left point ($I_{BL,x}, I_{BL,y}$) and its parameters of PTZ camera ($p_{BL}, t_{BL}$). To obtain a transformation ratio, we have
ratio$_x$ = $\frac{p_{TR} - p_{BL}}{I_{TR,x} - I_{BL,x}}$, (1)
ratio$_y$ = $\frac{t_{TR} - t_{BL}}{I_{TR,y} - I_{BL,y}}$. (2)

After the ratio is obtained, the PTZ camera parameter ($p, t$) can be calculated from the image coordinates of static camera by using the interpolation as
$p_{now} = p_{TR} - (I_w - I_{now,x}) \times ratio_x$, (3)
$t_{now} = t_{TR} - I_{now,x} \times ratio_y$, (4)

where $I_{now,x}$ and $I_{now,y}$ are the target coordinates from the image, $p_{now}$ and $t_{now}$ are the corresponding parameters of the PTZ camera, $p_{TR}$ and $t_{TR}$ are the PTZ parameters from the first point pair, and $I_w$ is the width of the static camera's image.

![](bbox=[0.32, 0.4, 0.7, 0.64])

# Fig. 2 The configuration of the proposed system.

This transformation process maps each coordinate ($I_{now,x}, I_{now,y}$) to a PTZ control parameter pair ($p_{now}, t_{now}$) and the PTZ camera can then be controlled with these parameters automatically. Although a non-linear mapping method may produce a better result, we choose to use the non-linear method for the computational efficiency. After determining the pan and tilt angles, the appropriate zooming value for PTZ camera has to be decided. We choose to divide the image of static camera into blocks with the dimensions equal to $I_w/b$ and $I_h/b$, where $I_w$ is the width and $I_h$ is the height of the image. The parameter $b$ is a proper value that depends on the image resolution and zooming ability of the PTZ camera. Since our PTZ camera offers an 18x optical zooming feature and the