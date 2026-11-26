The kinematic description of the mechanism with its two closed loop chains \( i = 1, 2 \) can be geometrically done with the cartesian end-effector coordinates \( \mathbf{X} = [x_e, y_e]^T \), the base coordinates \( \mathbf{A} = [x_{Ai}, y_{Ai}]^T \), which can be derived by \( L_{B_i} \) the actuator angles \( \mathbf{q}_i \) and the given geometric parameters \( L_{0i} \) with respect to the base frame \( \{0\} \). In eq. 9 the kinematic description of the mechanism is given, considering the parameters and variables shown in Figure 13 (a).

\(\mathbf{F} = \left[ \begin{array}{ c } x_e \\ y_e \end{array} \right] - \left[ \begin{array}{ c } x_{Ai} + cos(q_i) \cdot L_{1i} \\ y_{Ai} + sin(q_i) \cdot L_{1i} \end{array} \right]^2 - L_{i2}^2 = 0.\) (9)

Expression 9 provides a system of equations which relate the end-effector coordinated \( \mathbf{X} \) to the actuator coordinates \( \mathbf{q}_i \). The equation for the direct kinematic problem (DKP) has two solutions, in case of the RRRRR-mechanism. They constitute to different configurations of the mechanism (see Figure 13 (b)). Changing these configurations an actuator singularity occurs, when leaving from position C to C\'. In these actuator singularities can occur in the workspace or separate workspaces into different areas.

In order to reconfigure the mechanism or to use these different workspaces adequate strategies have to be developed, in case of \( DR \) II using the adaptive revolute joint. Assembling the adaptive revolute joint in point \( B_1 \) (see Fig. 13 (a)) and blocking it entirely, it is possible to treat the mechanism as a RRRR 4-bar structure, with one actuated revolute joint at base point \( A_1 \). According to the theorem of GRASHOF different kinds of 4-bar mechanisms exist, depending on the geometric aspect ratio of the links [Kerle (2007)]:

+   - \( l_{min} + l_{max} < l' + l'' \) ability to turn around
+   - \( l_{min} + l_{max} = l' + l'' \) ability to snap-through
+   - \( l_{min} + l_{max} > l' + l'' \) no ability to turn around.

\( l_{min} \) and \( l_{max} \) are the lengths of the shortest and the longest link in the structure and \( l', l'' \) are the lengths of the remaining links. In case of the shown 5-bar mechanism with the adaptive revolute joint, one link length can be adjusted according to the desired mechanism property. The resulting length \( L_R \) can be calculated by

\(\mathbf{L}_R = \sqrt{L_{12}^2 + L_{11}^2 - 2 \cdot L_{12} \cdot L_{11} \cdot cos(\Theta_1)}.\) (10)

Besides the aformentioned possibility to reconfigure the robot, it is feasible to develop strategies to pass through an actuator singularity in an assured manner by blocking and releasing the mechanism at point \( B_1 \) by means of the adaptive revolute joint. This reconfiguration strategy is shown in Fig. 14. The aspect ratios in the example are chosen by \( L_{11} / (L_{12} L_R) = 3/4 \). If the mechanism is close to a singular position (Fig. 14.1), the adaptive revolute joint will be locked. (\( \theta_1 = 40^\circ \)). The resulting 4-bar mechanism moves on a path, which is defined by a segment of a circle of radius \( L_R \) in an other of \( A_1 \) through the singular position (Figure 14.2). Subsequently, the mechanism can be another configuration, which is not a singular position (Fig. 14.3) and the adaptive joint can be released.

# 5.4 Case studies

In the previous paragraphs different approaches to reconfigure parallel robotic systems were explained on a theoretical level. In order to give examples and fields of application two