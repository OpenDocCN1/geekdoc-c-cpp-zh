![](bbox=[0.26, 0.1, 0.73, 0.31])

Fig. 3. Contact model.

# 4.3 Limb compliance and stiffness

Given an applied force on the end tip, any kinematic chain (on any given limb) experiences a deformation. This relation between the applied force and the corresponding deformation is defined as the “stiffness” of the kinematic chain. This stiffness can be related to two possibilities: the mechanical elasticity of the system and/or the dynamic behavior of the control system.

In general, for each joint there is a deflection component defined by:
\[\tau = K \Delta \phi\) (8)

where
\[K = \begin{bmatrix} k_1 & & 0 \\ & \ddots & \\ 0 & & k_N \end{bmatrix}.\) (9)

The relation between the force \(f_t\) and the corresponding spatial deformation \(\Delta p\) is determined from the following relationship:
\[\Delta p = J \Delta \phi.\) (10)

Solving Equation 8 for \(\Delta \phi\),
\[\Delta \phi = K^{-1} \tau.\) (11)

And substituting in Equation 10,
\[\Delta p = J K^{-1} \tau.\) (12)

Finally, from Equation 7 and Equation 12,
\[\Delta p = J K^{-1} J^T f_t,\) (13)

From this point the compliance matrix can be defined as:
\[C = J K^{-1} J^T.\) (14)

The impact phase can be divided into two stages: compression and restitution. During the compression stage, the elastic energy is absorbed by the deformation of the contact surfaces