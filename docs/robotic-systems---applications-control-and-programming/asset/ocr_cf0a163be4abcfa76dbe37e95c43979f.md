![](bbox=[0.35, 0.1, 0.65, 0.3])

Fig. 5. A schematic force/moment model for an articulated surface robot

For a surface limbed robot, the gravity forces exerted on it can be neglected; the non-linear term in Equation 1 then becomes \(c_h = H_b \dot{x}_b + H_{bm} \dot{\phi}_b\). Integrating its upper set with respect to time, we obtain the total momentum of the system as:

```
\(\mathcal{L} = \int_t^T F_{ex}^T dt = H_b \dot{x}_b + H_{bm} \dot{\phi}.\) (32)
```

Going back to Equation 2, and eliminating \(\dot{\phi}\), we can obtain the following equation:

```
\(\mathcal{L} = (H_b - H_m J_s^{-1})^{-1} \dot{x}_b + H_m J_s^{-1} \dot{x}_{ex}.\) (33)
```

In this way, if the system does depart from static stability, then the control system can identify this condition and bring the robot back to the statically stable condition.

# 4.7 Generalized control algorithm

Since walking is a continuous and cyclic process, we can consider two main types of control systems, a closed-loop control system and an event driven control system (Fig. 6). A general closed-loop system for controlling the continuous process of the walking gait can be considered. However, since the positioning of the end tip itself can be modeled as a discrete process, we use an event driven control system to identify the existence of such states and modify the closed-loop control depending upon the current state of the system. Given a motion command (a vector \(\dot{X}\)), the motion planning and control algorithm to move in the commanded direction and magnitude is carried out in the following way:

+   1. Use the gait planner presented in (Chacin & Yoshida, 2006) to plan the complete set of limb motions to move in the desired direction.
+   2. At time \(t\), compute link positions and velocities, recursively from link 0 to \(n\).
+   3. Set accelerations \(\ddot{x}_b\) and \(\dot{\phi}\) to zero, and external forces \(F_b\) and \(F_{ex}\) to zero, then compute the inertial forces recursively from link \(n\) to 0. The resultant forces on the coordinates \(x_b\) and \(\phi\) are equal to the non-linear flows \(c_b\) and \(c_m\), respectively.
+   4. Plan the end point trajectory of each limb \(\dot{x}_{exi}\) using the kinematics in Subsec. 4.6, so that ZMP satisfies the stability condition. Then obtain the end point velocity \(\dot{x}_{ex}\) along the trajectory.