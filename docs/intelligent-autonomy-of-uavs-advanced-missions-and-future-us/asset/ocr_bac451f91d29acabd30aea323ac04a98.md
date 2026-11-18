# 4.4.2.2 Coupled dynamics

This system is composed of the main components: a helicopter, a manipulator mounted on the fuselage, and the object itself. The task of this system is to fly closely enough to the object, to activate the sensor for object tracking, to go closer to the object, and to perform the manipulation task. The manipulation task can range from picking up objects to performing force interaction with an object for assembly operations. The control can be realized using one of the following approaches or their combinations [55]:

+   1. Completely decoupled control,
+   2. Coupling on the kinematical level,
+   3. Coupling on the dynamical level.

# Grasping task

A pick and place or insertion task requires a brief moment of loose coupling with the ground during the grasp or insertion. Gripper compliance reduces coupling forces/torques transmitted to the airframe. When grasping in hover, elastic gripper forces can be added to the helicopter flight dynamics. Another technique can be used such as in [83]. Considering a world-fixed inertial frame {O, X, Y, Z} and a body-fixed frame {Ob, Xb, Yb, Zb} centered at the multi-rotor center of gravity, the dynamic model of a multi-rotor is given by:

```
$$m\ddot{p}_b + mg_b = \mathbf{R}_b(\eta_b)(f_b^0 + f_b^p)$$
```

where \( p_b \in \mathbb{R}^3 \) is the position of the multi-rotor with respect to the inertial frame, \( \mathbf{R}_b(\eta_b) \in SO(3) \) is the rotation matrix, \( \eta = (\phi, \theta, \psi) \) Euler angles, \( m \) is the multi-rotor mass, \( \mathbf{I}_b \in \mathbb{R}^{3 \times 3} \) is its constant diagonal inertia matrix expressed with respect to the body-frame, \( \omega_b^b \in \mathbb{R}^3, \dot{\omega}_b^b \in \mathbb{R}^3 \) are respectively the angular velocity and acceleration vector of the multi-rotor expressed in the body frame, \( g_b = (0, 0, 9)^T \) is the gravity vector, \( f_b^0 \in \mathbb{R}^3 \) and \( \tau_b^0 \in \mathbb{R}^3 \) are respectively the external forces and torques input vectors acting on the aerial vehicle and expressed in the body-frame (effects of the manipulator on the helicopter, neglected aerodynamic effects, physical interaction of the system with the environment). In the multi-rotor, \( f_b^0 = (0, 0, u)^T \) and \( \tau_b^0 = (\tau_\phi, \tau_\theta, \tau_\psi)^T \) where \( u \) represents the thrust perpendicular to the propellers’ plane. Generally, an aerial manipulator consists of three components: a base (fixed to the landing gear of the multi-rotor), a multi-joint arm, and an end-effector. The center of gravity of the whole system is as close as possible to the multi-rotor geometric center. The instantaneous center of gravity position of each link \( i \), referred to as the arm fixed axis system \(\{O_0, X_0, Y_0, Z_0\}\), is given by:

```
$$[x_A^i, y_A^i, z_A^i, 0]^T = \mathbf{T}_i^0[x_A^i, y_A^i, z_A^i, 1]^T$$
```