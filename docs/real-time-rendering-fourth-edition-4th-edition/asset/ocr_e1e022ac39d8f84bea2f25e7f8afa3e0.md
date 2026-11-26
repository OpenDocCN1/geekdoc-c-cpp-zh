![](bbox=[0.247, 0.191, 0.757, 0.35])

**Figure 4.21.** The effect of varying the distance of the near plane from the origin. The distance $f' - n'$ is kept constant at 100. As the near plane becomes closer to the origin, points nearer the far plane use a smaller range of the normalized device coordinate (NDC) depth space. This has the effect of making the z-buffer less accurate at greater distances.

multiply with a point **p**, we can see that

$$\mathbf{v}=\mathbf{P}\mathbf{p}=\begin{pmatrix}\cdots\\\vdots\\dfrac{d p_z+e}{\pm p_z}\end{pmatrix}, \tag{4.77}$$

where the details of $v_x$ and $v_y$ have been omitted, and the constants $d$ and $f$ depend on the chosen matrix. If we use Equation 4.74, for example, then $d=-(f'+n')/(f'-n')$, $c=-2f'n'/(f'-n')$, and $v_z=-p_z$. To obtain the depth in normalized device coordinates (NDC), we need to divide by the $w$-component, which results in

$$z_{\mathrm{NDC}}=\frac{d p_z+e}{p_z}=d-\frac{e}{p_z}. \tag{4.78}$$

where $z_{\mathrm{NDC}}\in[-1,+1]$ for the OpenGL projection. As can be seen, the output depth $z_{\mathrm{NDC}}$ is inversely proportional to the input depth, $p_z$.

For example, if $n'=10$ and $f'=110$ (using the OpenGL terminology), when $p_z$ is 60 units down the negative $z$-axis (i.e., the halfway point) the normalized device coordinate depth value is 0.833, not 0. Figure 4.21 shows the effect of varying the distance of the near plane from the origin. Placement of the near and far planes affects the precision of the z-buffer. This effect is discussed further in Section 23.7.

There are several ways to increase the depth precision. A common method, which we call *reversed z*, is to store $1.0-z_{\mathrm{NDC}}$ [978] either with floating point depth or with integers. A comparison is shown in Figure 4.22. Reed [1472] shows with simulations