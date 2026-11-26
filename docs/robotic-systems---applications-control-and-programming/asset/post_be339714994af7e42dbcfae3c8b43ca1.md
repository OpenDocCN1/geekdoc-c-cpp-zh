
robots is presented below. The ABB IRB 140 kinematic structure diagram is shown in Figure 11 and its D-H parameters are given in Table 2.

| i | d_i | \theta_i | a_i | \alpha_i |
|---|---|---|---|---|
| 1 | d_1 | \theta_1 = 0^\circ | a_1 | -90^\circ |
| 2 | 0 | \theta_2 = -90^\circ | a_2 | 0^\circ |
| 3 | 0 | \theta_3 = 180^\circ | 0 | 90^\circ |
| 4 | d_4 | \theta_4 = 0^\circ | 0 | -90^\circ |
| 5 | 0 | \theta_5 = 0^\circ | 0 | 90^\circ |
| 6 | d_6 | \theta_6 = 90^\circ | 0 | 90^\circ |

Table 2. D-H parameters for the ABB IRB 140 Robot

The Fanuc M16 kinematic structure diagram is shown in Figure 12 and its D-H parameters are given in Table 3.

![](img/0d4685a922a097ef5678003d775e0a5f_381_0.png)

Fig. 11. Kinematic structure of the ABB IRB 140 robot

| i | d_i | \theta_i | a_i | \alpha_i |
|---|---|---|---|---|
| 1 | d_1 | \theta_1 = 0^\circ | a_1 | -90^\circ |
| 2 | 0 | \theta_2 = -90^\circ | a_2 | 180^\circ |
| 3 | 0 | \theta_3 = 180^\circ | a_3 | 90^\circ |
| 4 | d_4 | \theta_4 = 0^\circ | 0 | -90^\circ |
| 5 | 0 | \theta_5 = 0^\circ | 0 | 90^\circ |
| 6 | d_6 | \theta_6 = 180^\circ | 0 | 180^\circ |

Table 3. D-H parameters for the Fanuc M16 Robot

![](img/0d4685a922a097ef5678003d775e0a5f_382_0.png)

Fig. 12. Kinematic structure of the Fanuc M16 Robot

Using a commercial simulation and off-line programming software Workspace 5, the work window (subspace with 'normal to the base' orientation) is generated for the ABB IRB 140 robot. The black net represents the 2D workspace and the green coordinate frames represent the work window region. The 2D set of points for the ABB IRB 140 is presented in Figure 13. Similarly, the work window (subspace with 'normal to the base' orientation) is generated for the Fanuc M16 robot and this set of 2D points is presented in Figure 14.

![](img/0d4685a922a097ef5678003d775e0a5f_383_0.png)

Fig. 13. Work window for the ABB IRB 140 Robot for the 90 degree (normal) orientation

![](img/0d4685a922a097ef5678003d775e0a5f_383_1.png)

Fig. 14. Work window for the Fanuc M16 Robot for 90 degree (normal) orientation

Upon combining the procedures for the generation both work windows, an empirical formula for the joint five angle is developed, which is shown in equation (1).

\(\theta_2 = K\phi - (\theta_2 + K\theta_1)\) (1)

The parameter K in Equation 1 is calculated using the formula below:

\(K = \cos \alpha_2\) (2)

Where \(\alpha_2\) is the joint 2 twist angle.

The generalized algorithm for generating the work window for two different kinematic structures is given in Figure 15. This solution is valid for 6 DOF robots with rotational joints and the Fanuc and ABB robot kinematic structures. The outcome of the algorithm is either a 2D or 3D work window.

![](img/0d4685a922a097ef5678003d775e0a5f_384_0.png)

Fig. 15. Algorithm for work window generation

## 2.2.2 Generation of Work window using analytical equations

In the kinematic analysis of the manipulator position, there are two separate problems to be solved: the direct kinematics, and inverse kinematics. Assessing the direct kinematics involves solving the forward transformation equation to find the location of the hand in terms of the angles and displacements between the links. The angles and displacements between the links are called joint coordinates and are described with link variables, while the location of the hand in space is described using Cartesian coordinates. Inverse kinematics involves solving the inverse transformation equation to find the relationships between the links of the manipulator from the location of the hand in space. A serial link manipulator is a series of links, which connects the end-effector to the base, with each link connected to the next by an actuated joint. If a coordinate frame is attached to each link, the relationship between two links can be described with a homogeneous transformation matrix using D-H rules (Denavit & Hartenberg, 1955), and they are named ^{i-1}A_i, where i is number of joints.

```
^{i-1}A_i = 
[ cos θ_i  -cos α_i sin θ_i  sin α_i sin θ_i  a_i cos θ_i ]
[ sin θ_i   cos α_i cos θ_i  -sin α_i cos θ_i  a_i sin θ_i ]
[ 0         sin α_i          cos α_i          d_i        ]
[ 0         0                0                1          ]

(3)
```

```
^0 A_n = ^0 A_1 ^1 A_2 ^2 A_3 ... ^{i-1} A_i ... ^{n-1} A_n

(4)
```

Where ^0 A_n is the pose of the end-effector relative to base; ^{i-1} A_i is the link transform for the i^th joint; and n is the number of links. For the ABB IRB 140 robot, six homogeneous transformation matrices have been developed using Maple 12 symbolic manipulation software, Equation 2 and the D-H parameters from Table 2.

```
^0 A_1 = [ cos θ_1  -cos α_1 sin θ_1  sin α_1 sin θ_1  a_1 cos θ_1 ]   [ cos θ_1  0  -sin θ_1  a_1 cos θ_1 ]
[ sin θ_1   cos α_1 cos θ_1  -sin α_1 cos θ_1  a_1 sin θ_1 ] = [ sin θ_1  0   cos θ_1  a_1 sin θ_1 ]
[ 0         sin α_1          cos α_1          d_1        ]   [ 0        -1   0        d_1        ]
[ 0         0                0                1          ]   [ 0        0    0        1          ]

(5)
```

```
^1 A_2 = [ cos θ_2  -cos α_2 sin θ_2  sin α_2 sin θ_2  a_2 cos θ_2 ]   [ cos θ_2  -sin θ_2  0  a_2 cos θ_2 ]
[ sin θ_2   cos α_2 cos θ_2  -sin α_2 cos θ_2  a_2 sin θ_2 ] = [ sin θ_2   cos θ_2  0  a_2 sin θ_2 ]
[ 0         sin α_2          cos α_2          d_2        ]   [ 0        0        1  0            ]
[ 0         0                0                1          ]   [ 0        0        0  1            ]

(6)
```

```
$$
^2A_3 = \begin{bmatrix} \cos\theta_3 & -\cos\alpha_3\sin\theta_3 & \sin\alpha_3\sin\theta_3 & a_3\cos\theta_3 \\ \sin\theta_3 & \cos\alpha_3\cos\theta_3 & -\sin\alpha_3\cos\theta_3 & a_3\sin\theta_3 \\ 0 & \sin\alpha_3 & \cos\alpha_3 & d_3 \\ 0 & 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} \cos\theta_3 & 0 & -\sin\theta_3 & 0 \\ \sin\theta_3 & 0 & -\cos\theta_3 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}
$$
(7)
```

```
$$
^3A_4 = \begin{bmatrix} \cos\theta_4 & -\cos\alpha_4\sin\theta_4 & \sin\alpha_4\sin\theta_4 & a_4\cos\theta_4 \\ \sin\theta_4 & \cos\alpha_4\cos\theta_4 & -\sin\alpha_4\cos\theta_4 & a_4\sin\theta_4 \\ 0 & \sin\alpha_4 & \cos\alpha_4 & d_4 \\ 0 & 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} \cos\theta_4 & 0 & -\sin\theta_4 & 0 \\ \sin\theta_4 & 0 & \cos\theta_4 & 0 \\ 0 & -1 & 0 & d_4 \\ 0 & 0 & 0 & 1 \end{bmatrix}
$$
(8)
```

```
$$
^4A_5 = \begin{bmatrix} \cos\theta_5 & -\cos\alpha_5\sin\theta_5 & \sin\alpha_5\sin\theta_5 & a_5\cos\theta_5 \\ \sin\theta_5 & \cos\alpha_5\cos\theta_5 & -\sin\alpha_5\cos\theta_5 & a_5\sin\theta_5 \\ 0 & \sin\alpha_5 & \cos\alpha_5 & d_5 \\ 0 & 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} \cos\theta_5 & 0 & \sin\theta_5 & 0 \\ \sin\theta_5 & 0 & -\cos\theta_5 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}
$$
(9)
```

```
$$
^5A_6 = \begin{bmatrix} \cos\theta_6 & -\cos\alpha_6\sin\theta_6 & \sin\alpha_6\sin\theta_6 & a_6\cos\theta_6 \\ \sin\theta_6 & \cos\alpha_6\cos\theta_6 & -\sin\alpha_6\cos\theta_6 & a_6\sin\theta_6 \\ 0 & \sin\alpha_6 & \cos\alpha_6 & d_6 \\ 0 & 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} \cos\theta_6 & 0 & \sin\theta_6 & 0 \\ \sin\theta_6 & 0 & -\cos\theta_6 & 0 \\ 0 & 1 & 0 & d_6 \\ 0 & 0 & 0 & 1 \end{bmatrix}
$$
(10)
```

The ABB IRB 140 robot can now be kinematically modeled using Equations 4-10.

```
$$
^0A_6 = ^0A_1^1A_2^2A_3^3A_4^4A_5^5A_6
$$
(11)
```

The pose matrix of the end-effector relative to the base is presented in Equation 12.

```
$$
^0A_e = \begin{bmatrix} n_x & s_x & a_x & p_x \\ n_y & s_y & a_y & p_y \\ n_z & s_z & a_z & p_z \\ 0 & 0 & 0 & 1 \end{bmatrix}
$$
(12)
```

The end-effector orientation is defined with the rotation matrix. The upper 3X3 sub matrices of the homogeneous transformation matrices Equation 11, represents the rotational matrix, Equation 13. The graphical representation of the end-effector is shown in Figure 16.

```
$$
^0R_e = \begin{bmatrix} n_x & s_x & a_x \\ n_y & s_y & a_y \\ n_z & s_z & a_z \end{bmatrix}
$$
(13)
```
