space, this camera model will first project the point onto a pixel, $(\hat{u}, \hat{v})$, on a virtual, ideal image plane, represented by the following equation,

```
$$
\begin{pmatrix} \hat{u} \\ \hat{v} \\ 0 \\ 1 
\end{pmatrix} \sim 
\begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 
\end{pmatrix} 
\begin{pmatrix} R & t \\ 1 
\end{pmatrix} 
\begin{pmatrix} x \\ y \\ z \\ 1 
\end{pmatrix}, \quad (1)
$$
```

where~ denotes projective equivalent, that is, the two vectors have the same direction components, and the rotation matrix, \( R \in SO(3) \) and the translation vector, \( t \), are the extrinsic camera parameters. The extrinsic camera parameters describe the transformation between the world and camera coordinate systems. After the projection onto the ideal image plane, the lens distortion effect can be represented by

```
$$
\begin{pmatrix} \bar{u} \\ \bar{v} \\ 0 
\end{pmatrix} = 
\begin{pmatrix} \hat{u} \\ \hat{v} \\ 0 
\end{pmatrix} \frac{r^2 + 2\hat{u}^2}{r^2 + 2\hat{v}^2} \dots \quad (2)
$$
```

where(k1, k2, p1, p2) are the radial distortion coefficients, \((\bar{u}, \bar{v})\) are the normalized ideal image coordinates. These values are then transformed once again, so that we can have the projection onto the actual image plane, obtaining the pixel location on the image sensor \((u, v)\)

```
$$
\begin{pmatrix} u \\ v \\ 0 \\ 1 
\end{pmatrix} \sim 
\begin{pmatrix} f_u & 0 & u_c \\ 0 & f_v & v_c \\ 0 & 0 & 1 \\ 0 & 0 & 1 
\end{pmatrix} 
\begin{pmatrix} \bar{u} \\ \bar{v} \\ 1 
\end{pmatrix} \quad (3)
$$
```

where\(f_u\) and \(f_v\) are the horizontal and vertical effective focal lengths, \((u_c, v_c)\) represents the image center where the optical axis passes through. In combination with the distortion coefficients mentioned earlier, these eight sets of parameters are known as the camera's intrinsic parameters, which describe the optical properties of the camera. Overall, camera calibration requires both the extrinsic and intrinsic parameters to be determined.

In practice, this paper adopts Zhang's calibration method [6] to calculate the camera parameters. With this approach, a calibration plane with chessboard patterns is used to establish the reference coordinates. Using corner detection, the intersections of the black and white squares on the chessboard are determined, which allows us to establish the correspondence between the image pixels and the chessboard coordinate system, \((\hat{u}, \hat{v}) \to (x, y, 0)\), as the calibration data. The camera's linear parameters, \((f_u, f_v, u_c, v_c)\), can then be obtained using Zhang's calibration method. Nonlinear optimization are then used to calculate the distortion coefficients, \((k_1, k_2, p_1, p_2)\). Finally, all values are optimized to obtain optimized linear parameters.

# 3.2 Light source calibration

After the camera has been calibrated, the light source also needs calibration to perform further measurements. In 3D space, the light stripe projected by the projector forms a fan-shaped plane. The goal of light source calibration is to calculate the parameters for the light plane. Since the projected light plane and the calibration board intersect on a line in 3D space, all intersections will be located on this fan-shaped to