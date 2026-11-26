
in the controller. The output of the inverse dynamics block depends on whether the robot is in contact with the ground or in the air. To get the requested output of the block, the following SD/FAST functions were used: sdpos for the position, sdder2art to calculate the Jacobian matrix and sdmassmat, sidequicht, sdifrcmat to calculate the H, C and g matrices.

### 3.3.2 Direct dynamics

The direct dynamic model performs the integration of the equations of motion (17) and returns the states of the robot (q,q̇) depending on the input torque τ. In our case where Matlab/Simulink performs the integration, we only have to define the derivatives of the states (q,q̇). To calculate the derivatives of the states and to apply the input torque, the following functions were used: sdstate to get states, sderiv to get the derivatives of the states and sdhinge to set the torque.

![](img/0d4685a922a097ef5678003d775e0a5f_274_0.png)

Fig. 6. Inverse and direct dynamic model blocks in simulation environment Simulink

Special attention should be paid to switching between the dynamic models. Usually all movements start with the foot touching the ground. In case of vertical jumping the switch occurs when the ground reaction forces exerted by the robot in the vertical direction change direction from downwards to upwards. In the moment of the switch all joint states have to maintain their values. Hence continuity and dynamic consistency is achieved.

On the other hand when the robot lands, a force impact occurs and the joint velocities change their values. The joint velocities after the impact have to be calculated with regard to the robot configuration and the joint velocities before the impact by using equation (Zheng & Hemami, 1985):

\(\Delta q = H_{dyn}^{-1} S^T (S H_{dyn}^{-1} S^T)^{-1} \Delta v, \quad (18)\)

where H_air represents the H matrix of the system in the air, Δv represents the velocity change in the moment of the impact and Δq represents the resulting changes of the joint velocities at the impact. Matrix S defines the constraints of the impact and is equal to

\(S = \begin{bmatrix} 1 & 0 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 & 0 & 0 \end{bmatrix}. \quad (19)\)

To get the ground reaction force and the position of the toe, the following functions are used: sdifrc to calculate the reaction force and sdpos to calculate the position.

### 3.3.3 Control of the system

To control the robot to perform the vertical jump, two separate controllers were used, one for the push-off phase of the jump and the other for the flight phase of the jump. Furthermore, not all degrees of freedom of the robot can be actuated. Both degrees of freedom that describe the position of the toe (q1 and q2) and the degree of freedom in the passive toe joint (q3) are considered as free degrees of freedom that cannot be actuated by the robot. While the robot is in contact with the ground, position of the toe (q1 and q2) is fixed. In the free degrees of freedom the control torque should remain zero at all times. The system of dynamic equations that describe the robot can be divided into two parts, for actuated and inactivated joints separately.

$$
\begin{bmatrix}
H_{11} & H_{12} \\
H_{21} & H_{22}
\end{bmatrix}
\begin{bmatrix}
\ddot{q}_1 \\
\ddot{q}_2
\end{bmatrix}
+
\begin{bmatrix}
C_1 \\
C_2
\end{bmatrix}
+
\begin{bmatrix}
g_1 \\
g_2
\end{bmatrix}
=
\begin{bmatrix}
\tau_1 \\
\tau_2
\end{bmatrix},
$$

where \(\tau_1\) represents the degrees of freedom that cannot be actuated. This condition leads to

$$
H_{11}\ddot{q}_1 + H_{12}\ddot{q}_2 + C_1 + g_1 = 0, \\
H_{21}\ddot{q}_1 + H_{22}\ddot{q}_2 + C_2 + g_2 = \tau_2,
$$

Accelerations in the uncontrollable joints \(\ddot{q}_1\) are unknown and can therefore be eliminated. Combining both equations (21) we get

$$
\ddot{q}_1 = -H_{11}^{-1}(H_{12}\ddot{q}_2 + C_1 + g_1)
$$

and

$$
-H_{21}H_{11}^{-1}(H_{12}\ddot{q}_2 + C_1 + g_1) + H_{22}\ddot{q}_2 + C_2 + g_2 = \tau_2.
$$

Finally we get

$$
(-H_{21}H_{11}^{-1}H_{12} + H_{22})\ddot{q}_2 + (-H_{21}H_{11}^{-1}C_1 + C_2) + (-H_{21}H_{11}^{-1}g_1 + g_2) = \tau_2.
$$

We have acquired a new dynamic model with three degrees of freedom. The other degrees of freedom cannot be controlled directly, however they can be controlled indirectly using other conditions such as COM and ZMP.

### 3.3.4 Vertical jump controller

To assure the verticality of the jump, the robot’s COM has to move in the upward direction above the support polygon during the push-off phase of the jump. The second condition, which refers to the balance of the robot during the push-off phase, is the position of the zero moment point (ZMP). Both conditions are described in details in (Babič et al. 2006). The vertical system consists of a phase when the robot is in contact with the ground and a phase when the robot is in the air without any contact with the environment. To sufficiently control the vertical jump we used ground model of the robot in the former case and air model of the robot in the latter case. Switching between the models was performed by controller on the basis of the foot switch.

In the push-off phase of the jump we controlled the position of the COM and ZMP in such a way that the robot performed a vertical jump. The task of the controller in the flight phase of the jump was to stop the motion in all joints and to prevent the mechanical damage by overextension of the joints. At this point we did not consider any strategies for the landing phase of the jump.

To control all joints we used the controller described by

\( H_{mot}\ddot{q}_x + C_{mot} + g_{mot} = \tau_{2x}, \quad (25) \)

where \(\tau_{2x}\) is the control torque and \(\ddot{q}_x\) is the control acceleration of all active degrees of freedom. \(\ddot{q}_{2x}\) is defined as

\( \ddot{q}_{2x} = \ddot{q}_{1x} + K_p e + K_d \dot{e}, \quad e = q_{1x} - q_2. \quad (26) \)

Here, \( q_{1x} \) and \( q_2 \) are the desired and the actual joint positions of the joints, respectively. The desired joint trajectory during the jump is defined with regard to the COM and ZMP as described in (Babič et al. 2006).

Fig. 7 schematically shows the complete system consisting of the controller and the direct dynamic model of the robot. The controller includes both ground and air controllers of the vertical jump. These two controllers are merged together as shown in Fig. 8.

![](img/0d4685a922a097ef5678003d775e0a5f_276_0.png)

Fig. 7 Block diagram of robotic system consisting of controller and direct dynamic model of robot

![](img/0d4685a922a097ef5678003d775e0a5f_276_1.png)

Fig. 8 Block diagram of vertical jump controller made of two separate controllers for push-off and flight phases of vertical jump

### 3.4 Vertical jump experiments

Based on the numerical results, we performed vertical jumping experiments with the hardware prototype and the controller described above. Joint torques obtained in the simulation study were used as the desired joint torques for the experiments. In the first case we performed squat vertical jumps for a conventional robot that does not have a biarticular link. In the second case we performed squat vertical jumps for a biarticular legged robot. In this latter case the robot was equipped with biarticular link that represents the gastrocnemius muscle in a human leg.

The robot performed jumps on a force platform that was used to measure ground reaction forces generated by the robot during the push-off and landing phases of the vertical jump. By double integration of the measured forces that are proportional to the acceleration of the robot's center of mass during the jump, the trajectory of the robot's center of mass is determined during the vertical jump experiments. In this way we obtained the height of the jump of the robot without the biarticular link (0.11m) and the height of the jump of the biarticular legged robot (0.13m). The biarticular legged robot jumped approximately 18% higher than the conventional robot.

A typical sequence of the vertical jump performed by the biarticular legged robot is shown in Fig. 9. Images in the first row show the robot between the beginning of the push-off phase of the jump and the moment when the robot reached the maximal height of the jump. In the second row of Fig. 9 the second part of the flight phase and the landing phase is shown.

![](img/0d4685a922a097ef5678003d775e0a5f_277_0.png)

Fig. 9. A sequence of the biarticular legged robot performing a vertical jump experiment

## 4. Acknowledgement

This investigation was supported by the Slovenian Ministry of Education, Science and Sport. Thanks to Borut Lenart, Jozef Stefan Institute for designing the robot prototype and to Damir Omrčen, Jozef Stefan Institute for designing the vertical jump controller and for the help with the experiments.
