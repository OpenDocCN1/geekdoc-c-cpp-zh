
additionally a fourth rotary axis can be mounted at the end-effector platform. Thus, a hybrid kinematic structure occurs. In Figure 9 the kinematic structure of the TRIGLIDE robot without the rotary axis is shown.

![](img/0d4685a922a097ef5678003d775e0a5f_409_0.png)

Fig. 10. Prototype of the TRIGLIDE robot (left); Usable working-configurations and resulting overall workspace (right).

In case of the TRIGLIDE robot the change between different configuration workspaces is accomplished by passing through singularities. Implemented strategies to go through the different singularity type are described in Budde (2010). In Figure 10 the prototype of the TRIGLIDE robot is shown as well as the desired main-workspaces and the resulting overall workspace.

As mentioned before the so-called change-over configurations have to be captured in order to reach the main-workspaces, which are mostly capable to fulfill requirement spreads regarding workspace. Several configurations are shown in Figure 11. The presented approach to reconfigure the TRIGLIDE robot leads to challenging tasks in control. The necessary steps and the adapted control strategy is explained in Maass (2006).

To complete the explanation of the named reconfiguration approaches for parallel robots, the next paragraph deals with DR II with a focus on adaptive machine elements.

## 5.3 Dynamic reconfiguration type II

Unlike the aforementioned reconfiguration strategies, the adjustment of geometric parameters is the subject of DR II. Here, the variation of strut length or the modification of kinematic DoF by joint couplings or lockings e.g. in order to avoid singularities or dislocate them are reasonable reconfiguration scenarios. Since this reconfiguration strategy demands no shut-down of the system, specific machine elements are required. In Schmitt (2010) an adaptive revolute joint is presented. Besides the basic functions of a passive joint, this revolute joint enables adaptation of friction and stiffness. This functionality is based on the so-called quasi-static clearance adjustment in the bearings using piezoelectric actuators Stecher (2007). This clearance modification between the inner and outer ring leads to an adaptation of friction and stiffness (see Fig. 12 a). Depending on the previous friction moment caused by the preload of the bearings the realized prototype enables continuous locking of rotary DoF by friction magnification of 440 percent [Ikermann (2011)]. In Figure 12 the first prototype of the adaptive revolute joint is illustrated. In order to demonstrate a reconfiguration strategy of parallel mechanisms in the sense of DR II with an adaptive machine element a simple RRRRR-mechanism is further considered, following Schmitt (2010). The RRRRR-mechanism is a fully closed-loop planar parallel

![](img/0d4685a922a097ef5678003d775e0a5f_410_0.png)

Fig. 11. Main-workspaces in working configuration (top); Selected changeover configurations (middle, bottom) of the TRIGLIDE robot.

![](img/0d4685a922a097ef5678003d775e0a5f_410_1.png)

Fig. 12. Effect principle and realized prototype of the adaptive revolute joint used for dynamic reconfiguration type II.

manipulator with two DoF. The cranks at the base points A1 and A2 are actuated. The two passive rods L12 and L22 are coupled to each other by a passive revolute joint in the end-effector point C. The kinematic chain originating at base A1 and the corresponding crank is connected by the described adaptive revolute joint, which is marked by ⊗ (see Figure 13).

![](img/0d4685a922a097ef5678003d775e0a5f_410_2.png)

Fig. 13. Kinematic scheme and geometries of the RRRRR-mechanism (a) and solutions of the DKP (b).

The kinematic description of the mechanism with its two closed loop chains \( i = 1, 2 \) can be geometrically done with the cartesian end-effector coordinates \( \mathbf{X} = [x_e, y_e]^T \), the base coordinates \( \mathbf{A} = [x_{Ai}, y_{Ai}]^T \), which can be derived by \( L_{B_i} \) the actuator angles \( \mathbf{q}_i \) and the given geometric parameters \( L_{0i} \) with respect to the base frame \( \{0\} \). In eq. 9 the kinematic description of the mechanism is given, considering the parameters and variables shown in Figure 13 (a).

\(\mathbf{F} = \left[ \begin{array}{ c } x_e \\ y_e \end{array} \right] - \left[ \begin{array}{ c } x_{Ai} + cos(q_i) \cdot L_{1i} \\ y_{Ai} + sin(q_i) \cdot L_{1i} \end{array} \right]^2 - L_{i2}^2 = 0.\) (9)

Expression 9 provides a system of equations which relate the end-effector coordinates \( \mathbf{X} \) to the actuator coordinates \( \mathbf{q}_i \). The equation for the direct kinematic problem (DKP) has two solutions, in case of the RRRRR-mechanism. They constitute different configurations of the mechanism (see Figure 13 (b)). Changing these configurations an actuator singularity occurs, when leaving from position C to C\'. In these cases, actuator singularities can occur in the workspace or separate workspaces into different areas.

In order to reconfigure the mechanism or to use these different workspaces adequate strategies have to be developed, in case of DR II using the adaptive revolute joint. Assembling the adaptive revolute joint in point \( B_1 \) (see Fig. 13 (a)) and blocking it entirely, it is possible to treat the mechanism as a RRRR 4-bar structure, with one actuated revolute joint at base point \( A_1 \). According to the theorem of GRASHOF different kinds of 4-bar mechanisms exist, depending on the geometric aspect ratio of the links [Kerle (2007)]:

- \( l_{min} + l_{max} < l' + l'' \) ability to turn around
- \( l_{min} + l_{max} = l' + l'' \) ability to snap-through
- \( l_{min} + l_{max} > l' + l'' \) no ability to turn around.

\( l_{min} \) and \( l_{max} \) are the lengths of the shortest and the longest link in the structure and \( l', l'' \) are the lengths of the remaining links. In case of the shown 5-bar mechanism with the adaptive revolute joint, one link length can be adjusted according to the desired mechanism property. The resulting length \( L_R \) can be calculated by

\( L_R = \sqrt{L_{12}^2 + L_{11}^2 - 2 \cdot L_{12} \cdot L_{11} \cdot cos(\Theta_1)}.\) (10)

Besides the aforementioned possibility to reconfigure the robot, it is feasible to develop strategies to pass through an actuator singularity in an assured manner by blocking and releasing the mechanism at point \( B_1 \) by means of the adaptive revolute joint. This reconfiguration strategy is shown in Fig. 14. The aspect ratios in the example are chosen by \( L_{11} / (L_{12} L_R) = 3/4 \). If the mechanism is close to a singular position (Fig. 14.1), the adaptive revolute joint will be locked. (\( \theta_1 = 40^\circ \)). The resulting 4-bar mechanism moves on a path, which is defined by a segment of a circle of radius \( L_R \) centered at \( A_1 \) through the singular position (Figure 14.2). Subsequently, the mechanism can be another configuration, which is not a singular position (Fig. 14.3) and the adaptive joint can be released.

## 5.4 Case studies

In the previous paragraphs different approaches to reconfigure parallel robotic systems were explained on a theoretical level. In order to give examples and fields of application two

![](img/0d4685a922a097ef5678003d775e0a5f_412_0.png)

Fig. 14. Strategy of passing through singularity by blocking the adaptive joint.

case studies are explained and the benefits of reconfigurable robots are shown. The first one deals with the reconfiguration of a pick-and-place robot to an assembly robot, using the approach of static reconfiguration. Another case study is the classification of solar cells under consideration of their efficiency. This case study will illustrate an example of dynamic reconfiguration of type I.

### 5.4.1 Example I - reconfiguration of a “pick-and-place” robot into an assembly robot

In order to highlight the introduced procedure and the concept of static reconfiguration in this section case study is presented. Therefore, a “pick-and-place” robot should be reconfigured for an assembly task, while handling object and DoF of the system remain the same. To demonstrate the reconfiguration concept the kinematic structure described in section 5.1 is used. The use case assembly is characterised by a small workspace. However, higher process forces and accuracy are required. At the same time the performance (in this case higher numbers of assembly cycles per minute) compared with the “pick-and-place” task is not such important. The lifetime cost should be minimal. With regard to the introduced reconfiguration modules (see section 5.1), a change of the rack radius \( RM_x \) leads to a meaningful reconfiguration concept.

![](img/0d4685a922a097ef5678003d775e0a5f_412_1.png)

Fig. 15. Relation network for the static reconfiguration of a two DoF parallel mechanism.
