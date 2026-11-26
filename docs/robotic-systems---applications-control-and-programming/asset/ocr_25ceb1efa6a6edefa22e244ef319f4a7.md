the path from the origin to the point P1, T02 the path from P0 to P2 and T03 the path from P0 to P3.

\( T^0_1 (\beta_1, \alpha_2, \gamma_1) = R_z(\alpha_1) R_y(\gamma_1) R_x(\beta_1) T_z(l_1) \)
\( T^0_2 (\beta_1, \alpha_2, \gamma_1, \alpha_2, \beta_2) = T^0_1 R_z(\alpha_2) R_y(\beta_2) T_z(l_2) \) (5)
\( T^0_3 (\beta_1, \alpha_2, \gamma_1, \alpha_2, \beta_2, \alpha_3, \beta_3, \gamma_3) = T^0_2 R_z(\alpha_3) R_y(\beta_3) R_x(\gamma_3) \)

The order of multiplication of each matrix is given according to an observation analysis; the orientation due to the consecutive operations on the rotation matrix could make variations into the final response, affecting both the visualization and the position of a point of the system. It’s important to be clear in what will be the order of the final equation (5), this gives an analysis of what happened into the arm with the variation of each joint. This analysis is compatible to both arms, only changes the direction of the rotation, remembering that according to the established parameters of the homogeneous transformation, every rotation made counter the clock is considered positive.

![](bbox=[0.11, 0.4, 0.85, 0.82])

Fig. 4. Different positions of the arm