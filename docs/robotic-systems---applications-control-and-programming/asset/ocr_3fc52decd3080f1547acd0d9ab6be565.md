where, \(q \in R^n\) is the vector of generalized coordinates, and \(\tau\) is the generalized force (or torque) applied to the system through the actuators. The dynamical behavior of a 6DOF robotic couch, has been investigated. Proposed approach is explained below.

# 3.1 Parallel robotic platform

The HexaPOD is a special type of Stewart Platform, i.e., a parallel robotic manipulator. The parallel robotic mechanism consists of a rigid body top plate, or mobile plate, connected to a fixed base plate and is defined by at least three stationary points on the grounded base connected to six independent kinematic legs. Typically, the six legs are connected to both the base plate and the top plate by universal joints in parallel located at both ends of each leg. The legs are designed with an upper body and lower body that can be adjusted, allowing each leg to be varied in length as in Fig. 10.

![](bbox=[0.12, 0.41, 0.87, 0.55])

Fig. 10. HexaPOD robotic couch, a) External isometric view with moving coordinate system, b) External schematic view with fixed coordinate system, c) Schematic of the leg

In this study, we have used the following notations for modeling the HexaPOD, i.e. the Stewart platform. Refering figure 2 we have assigned an inertial frame (X,Y,Z) at the center O of the lower platform, i.e. the BASE, and assigned another moving coordinate system (x,y,z) at the center of the top plate, i.e. the TOP. The BASE frame is assigned and called as fixed frame and the TOP frame is moving and is called as moving frame.

To specify the configuration of the 6DOF Stewart Platform, six independent position-orientation variables are needed. Denote the position of the origin of the TOP frame with respect to the BASE frame \(\{p_x, p_y, p_z\}^T\). The orientation is not defined by the standard Euler angles, but by rotating the TOP frame first about the fixed X-axis by \(\alpha\) then about fixed Y-axis by \(\beta\) and finally about Z-axis by \(\gamma\). We denote \(R_X(\alpha)\), \(R_Y(\beta)\) and \(R_Z(\gamma)\) as the three matrices that represent basic rotations as follows:

```
\(R_x(\alpha)=\left[\begin{array}{ c c c }
1 & 0 & 0 \\
0 & C\alpha & -S\alpha \\
0 & S\alpha & C\alpha
\end{array}\right], R_y(\beta)=\left[\begin{array}{ c c c }
C\beta & 0 & S\beta \\
0 & 1 & 0 \\
-S\beta & 0 & C\beta
\end{array}\right], R_z(\gamma)=\left[\begin{array}{ c c c }
C\gamma & -S\gamma & 0 \\
S\gamma & C\gamma & 0 \\
0 & 0 & 1
\end{array}\right]\) (14)
```