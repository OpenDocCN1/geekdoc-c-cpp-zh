# 2.1.2 Spatial quantities

+   $H_j$: spatial-axis (map matrix) of joint $j$. For a joint with one rotational degree of freedom (DOF) around z-axis, $H_j$ is given by:

```
H_j = \begin{bmatrix} 0 \\ 0 \\ 1 \\ 0 \\ 0 \\ 0 \end{bmatrix}
```

+   $V_j = \begin{bmatrix} \omega_j \\ v_j \end{bmatrix} \in \Re^6$: spatial velocity of point $O_j$

+   $I_j \in \Re^{6 \times 6}$: spatial inertia of body $j$

The spatial inertia of body $j$ about its center of mass, $G_j$, is denoted by $I_{G_j}$ and is given by:

```
I_{G_j} = \begin{bmatrix} I_{G_j} & 0 \\ 0 & m_j U \end{bmatrix} \in \Re^{6 \times 6}
```

where $I_{G_j}$ is the second moment of mass of link $j$ about its center of mass and $m_j$ is the mass of link $j$. The spatial inertia $I_j$ can be calculated by:

```
I_j = S_j^T I_{G_j} S_j^T
```

Where $s_j$ represents the position vector from $O_j$ to $G_j$

+   $V_{N+1} \in \Re^6$: spatial velocity of the end effector

# 2.1.3 Global quantities

The following global quantities are defined for $j = N$ to 1

+   $\dot{Q} = Col(\dot{Q}_j)$: vector of joint velocity

+   $\mathcal{V} = Col(V_j) \in \Re^{6N}$: global vector of spatial velocities.

+   $\mathcal{H} = Diag(H_j) \in \Re^{6N \times N}$: global matrix of spatial axis.

+   $\mathcal{M} = Symmetric positive definite (SPD) mass matrix

# 2.2 General notation

With any vector $V = [V_x V_y V_z]^t$, a tensor $\tilde{V}$ can be associated whose representation in any frame is a skew symmetric matrix given by:

```
\tilde{V} = \begin{bmatrix} 0 & -V_z & V_y \\ V_z & 0 & -V_x \\ -V_y & V_x & 0 \end{bmatrix}
```

The tensor $\tilde{V}$ has the property that $\tilde{V} = -V^t$ and $\tilde{V}_1 V_2 = V_1 \times V_2$ i.e., it is the vector cross-product operator. A matrix $\tilde{V}$ associated to the vector $V$ is defined as: