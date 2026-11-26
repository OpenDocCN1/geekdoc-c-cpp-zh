
joint between the tip of the foot and the ground. A model, whose foot is connected to the ground by a rotational joint, is applicable only for the push-off and landing phases of the vertical jump and is not applicable for the flight. As the motion of the COG during the flight is simply described and depends only on the speed vector of the COG just prior to the take-off, this simplification does not present any limitations. Fig. 2 shows the planar model of the musculoskeletal system, composed of four rigid bodies that represent the foot, shank, thigh and trunk together with the head and both upper extremities. The origin of the base coordinate system is in the centre of the virtual joint that connects the foot with the ground.

![](img/0d4685a922a097ef5678003d775e0a5f_263_0.png)

Fig. 2 Planar model of the musculoskeletal system

Passive constraints in the hip, knee and ankle that define the range of motion of these joints were modelled as simple nonlinear springs (Audu and Davy; 1985; Davy and Audu, 1987). Fig. 2 also shows the model of the biarticular link that consists of the gastrocnemius muscle (GA) with stiffness \(k_{CA}\) and damping \(b\) and the Achilles tendon (AT) with stiffness \(k_{AT}\). Contrary to the real gastrocnemius muscle, biarticular link cannot contract. It can only be enabled or disabled at different moments during the push-off phase of the jump. High penetration angle of the gastrocnemius muscle fibres suggests that the predominant role of the m. gastrocnemius is not in its contraction but in its ability to bear high forces and to enable the energy transportation from the knee to the ankle (bogert et al., 1989; Legrenzi et al., 1997). Therefore our simulated biarticular link that cannot contract and can only be enabled or disabled is considered as an appropriate model for this study. Insertions of the biarticular link on the foot (B) and thigh (C) have been determined from the muscle data provided by Brand et al. (1982) and Delp (1990).

Vector of the force in the biarticular link f is

\( f = k \cdot (BC - BC_t) \cdot b \cdot \vec{BC} \), (1)

where k represents the stiffness of the m. gastrocnemius and Achilles tendon connected in series, BC is the vector between the insertions of the biarticular link on the foot and thigh, BCt is the vector BC in the moment of the gastrocnemius muscle activation. Force in the biarticular link f causes a torque in the ankle joint

\( Q_{bi2} = -|r_b \times f| \), (2)

where rb is the moment arm vector from the centre of the ankle joint to the insertion of the biarticular link on the foot and a torque in the knee joint

\( Q_{bi3} = |r_c \times f| \), (3)

where rc is the moment arm vector from the centre of the knee joint to the insertion of the biarticular link on the thigh.

Motion of the musculoskeletal system is written with a system of dynamic equations of motion

\( H(q)\ddot{q} + h(q, \dot{q}) + G(q) = Q_{pas} + Q_{bi} + Q_{new} \), (4)

where Qpas is the vector of joint torques caused by the passive constraints in the joints and Qbi is the vector of joint torques caused by the biarticular link. Qnew is the vector of joint torques caused by muscles and represents the input to the direct dynamic model of the musculoskeletal system. The output from the direct dynamic model is the vector of joint displacements q. We determined parameters of (4) H(q), h(q, q̇), G(q) using the equations published by Asada and Slotine (1986). Simulation diagram of the direct dynamic model of the musculoskeletal system is shown in the shaded rectangle of the Fig. 3.

## 2.1.2 Motion control

Motion controller of the musculoskeletal system was designed to meet the following four requirements:

- 1. Perpendicular projection of the body's COG on the ground coincides with the virtual joint that connects the foot with the ground during the entire push-off phase of the vertical jump. Therefore balance of the jumper and verticality of the jump is assured. Equation that describes this requirement is

\(\dot{x}_t^d(t) = 0\), (5)

where \(x_t^d(t)\) is the distance between the desired perpendicular projection of the body's COG on the ground from the origin of the base coordinate system in time t.

- 2. Motion controller assumes the desired vertical movement of the body's COG relative to the ankle \(y_{TA}^d(t)\). By controlling the movement of the body's COG relative to the ankle, we excluded the influence of the biarticular link on the motion \(y_{TA}^d(t)\). Therefore parameters of the biarticular link can be varied and optimized for a certain desired motion of the body's COG relative to the ankle.

- 3. Motion controller assures a constant angle of the foot relative to the ground \( q_1 \) before the biarticular link activation occurs. Thus the number of degrees of freedom of the model remains constant during the push-off phase of the vertical jump

- 4. In the moment, when the biarticular link activates, motion controller sets the torque in the ankle joint \( Q_2 \) to zero and thus enable a free motion of the foot relative to the ground. By setting the torque in the ankle joint to zero, the motion in the ankle joint is only a function of the motion in the knee joint that is transmitted to the ankle by the biarticular link.

Motion controller that considers the requirement (5) and enables the desired vertical motion of the COG relative to the ankle \( y_a^d(t) \) in the base coordinate system is

```
\(\ddot{x}_r^c = \begin{bmatrix} 0 \\ y_{T,r}^d + \dot{y}_{A,r} \end{bmatrix} + k_p \left( \begin{bmatrix} 0 \\ y_{T,r}^d - y_{A,r} \end{bmatrix} - x_r^c \right) + k_d \left( \begin{bmatrix} 0 \\ y_{T,r}^d + \dot{y}_{A,r} \end{bmatrix} - \dot{x}_r^c \right), \quad (6)\)
```

where \( k_p \) and \( k_d \) are coefficients of the PD controller, \( \ddot{x}_r^c \) is the vector of the control acceleration of the COG in the base coordinate system, \( y_A \) is the current height of the ankle joint relative to the ground, \( x_r, \dot{x}_r \) are the vectors of the current speed and position of the COG in the base coordinate system.

The relation between the vector of the control speed of the COG in the base coordinate system \( \dot{x}_r^c \) and the vector of the control angular velocities in the joints \( \dot{q}_r \) is

```
\(\dot{x}_r^c = \mathbf{J}_r \dot{q}_r, \quad (7)\)
```

where \( \mathbf{J}_r \) is the Jacobian matrix of the COG speed in the base coordinate system. Equation (7) represents an underdetermined system of equations. From the requirement that the motion controller assures a constant angle of the foot relative to the ground \( q_1 \) before the biarticular link activation occurs, follows the condition

```
\(\dot{q}_{r,1} = 0. \quad (8)\)
```

An additional condition that abolishes the underdetermination of (7) is the relationship of the knee and hip angles

```
\(\dot{q}_{r,4} = n \cdot \dot{q}_{r,5}. \quad (9)\)
```

where \( n \) is the coefficient that describes the relationship.

By substitution of (8) and (9) into (7) we get a relationship between the vector of the control speed of the COG in the base coordinate system \( \dot{x}_r^c \) and the vector of the control angular velocities in the ankle and knee joints \( \dot{q}_r^t \).

```
\(\dot{x}_r^c = \mathbf{J}_r^t \dot{q}_r^t, \quad (10)\)
```

where \( \mathbf{J}_r^t \) is a new Jacobian matrix of the centre of gravity speed in the base coordinate system. Differentiation of (10) with respect to time yields

```
\(\ddot{q}_r^c = \begin{bmatrix} \ddot{q}_{r,2} \\ \ddot{q}_{r,3} \end{bmatrix} = \mathbf{J}_r^{t-1} (\ddot{x}_r^c - \dot{\mathbf{J}}_r^t \dot{q}_r^t), \quad (11)\)
```

where

$\dot{q}' = \begin{bmatrix} \dot{q}_2 \\ \dot{q}_3 \end{bmatrix} \quad (12)$

On the basis of conditions (8) and (9) and relation (11) we define control angular accelerations in all four joints

$\ddot{q}_c = \begin{bmatrix} 0 \\ \ddot{q}_2 \\ \ddot{q}_3 \\ n\ddot{q}_3 \end{bmatrix} \quad (13)$

By substitution of (13) into a system of dynamic equations of motion (4) we get control torques in joints \( Q_{mor} \) that we need to control the model of the musculoskeletal system

$Q_{mor} = H(q)\ddot{q}_c + h(q, \dot{q}) + G(q) \quad (14)$

Direct dynamic model of the musculoskeletal system together with the motion controller compose the birobotic model of the vertical jump. Simulation diagram for the simulation of the vertical jump is shown in Fig. 3. Inputs into the simulation diagram are the desired trajectory of COG relative to the ankle \( y^d_{TA} \) and a signal for biarticular link activation \( a \). Output from the simulation diagram is the vector of body's COG position \( x_T \).

![](img/0d4685a922a097ef5678003d775e0a5f_266_0.png)

Fig. 3. Simulation diagram for the simulation of the vertical jump. Inputs into the simulation diagram are the desired trajectory of the COG relative to the ankle and a signal for biarticular link activation. Output from the simulation diagram is the vector of jumper's COG position
