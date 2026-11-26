
of the impacting bodies. In the restitution stage the elastic energy stored in the compression stage is released back to the bodies making the relative velocity greater than zero. The robot can be modeled as a mass-spring system (Fig. 3) with a purely elastic contact at its end tips (Chacin & Yoshida, 2008). As a result, the following relation between the mass, the velocity and the force should hold:

```
2mv = F\Delta t (15)
```

Isolating the reaction force, we have:

```
F = \frac{2mv}{\Delta t} (16)
```

Now, considering the time of contact as a function of the mass of the system m and the stiffness coefficient of the limbs K, we have:

```
\Delta t = \pi \sqrt{\frac{m}{K}} (17)
```

Finally, from Equation 16 and Equation 17,

```
F_{contact} = \frac{2}{\pi} (\sqrt{mK}) v (18)
```

with

```
F_{contact} = \sum_{i=1}^{N} f_i (19)
```

where N is the number of limbs in contact at landing.

## 4.4 Contact dynamics

In commonly used contact models (Brach, 1991; Keller, 1986), the relationship of momentum exchange and force-time product assumes infinitesimal impact. However, the infinitesimal impact between two single rigid bodies is a much idealized case. When modeling the ground (natural terrain), it is usually observed that as the stiffness coefficient is lowered, greater penetration in the ground occurs. The lower the damping constants, the longer the vibrations occur. However, a very high increment in stiffness or in damping constants in the limbs' model produces instabilities in simulations due to numerical issues that can be avoided by using a rigid limb, thus reducing the model order. The following discussion looks at how to determine the contact force Fex (Der Stapfen et al., 1999).

Where there is friction at a contact point, the friction force at a point acts tangential to the contact surface. We will denote the magnitude of the friction force at the i-th contact as ffi, and magnitude of the normal force as fni. To specify the tangential acceleration and friction force completely in a three-dimensional system, we would also need to specify the direction of the acceleration and friction force in the tangent plane (Gilardi & Shraf, 2002; Yoshida, 1999).

Since the authors assume a model with a purely elastic deformation in the normal (z) direction of the contact point, and Coulomb friction in the tangential directions, we have the following general expressions from Fig. 4:

```
f_{ci-tg} = f_{ci} cos\theta (20)
```

```
f_{ci-normal} = f_{ci} sin\theta (21)
```

where \theta is the angle of the surface normal.

![](img/0d4685a922a097ef5678003d775e0a5f_333_0.png)

Fig. 4. Decomposition of the contact forces.

Next, the coefficient of friction can be denoted as:

```
\mu = \frac{f_{ci}}{f_{ci-normal}} > \frac{f_{x}cos\theta}{f_{x}sin\theta} (22)
```

```
\mu > f_{ci}tan\theta\delta. (23)
```

Considering $F_{contact} = f_{ci}$ on the last expression, and using Equation 16 we have,

```
\mu > \frac{2mv_0}{\Delta t}tan\theta\delta. (24)
```

And substituting Equation 17,

```
\frac{tan\theta\mu}{2m} (\pi (\frac{m}{k})^{1/2}) > v. (25)
```

Equation 25 shows that the considered contact stability will strictly depend on the approach velocity of the robot.

Quasi-static stability is a more general stability criterion than that used in the previous discussion. Under this condition, inertia forces are included but limb dynamics are not separately considered; the masses of the limbs are considered with that of the body. In the previous argument, quasi-static stability is partly assumed, provided all the normal components of the contact points $f$ are positive. Since the contact point cannot support a negative normal force (as shown in Fig. 4), the appearance of a negative force indicates that the given limb will lift and, since it cannot provide the required movement from the center of mass, the robot will jump in a microgravity environment like MINERVA (Yoshimitsu et al., 2001).

## 4.5 Motion control

If a robot is to successfully achieve walking with static stability, the control system must ensure that the behavior of the robot does not deviate from the following stable condition.

```
\(\sum_{i=1}^m m_i f_i + m_o g = 0\) (26)
```

```
\(\sum_{i=1}^m p_i \times f_i = 0\) (27)
```

To remain balanced, the robot must be able to apply forces with its end tips on the terrain that compensate for gravity without slipping. A necessary condition is that the robot's center of mass lies above the support polygon. But on an irregular surface, the support polygon does not always correspond to the base of the contact points. To compute the support polygon the contact interface (all contact points) is modeled as shown in (Chacin, 2007), with

```
\(\|f_n\| \ge 0\) (28)
```

```
\(\|f_t\| \le \mu \|f_n\|.\) (29)
```

The support polygon is the projection of these polyhedrons onto the global coordinate system. The body attitude also needs to be controlled in order for the robot to maintain static balance. Assuming that the robot is well balanced in the lateral plane, the body attitude at any given moment is an important determinant of the acceleration experienced by the center of mass (COM) in the sagittal plane. If the desired value of the acceleration output is known at all times throughout the gait cycle, then a corrective action can be generated which will maintain the robot in a stable state. If the body attitude needs to be increased or decreased depending upon the error signal, and assuming that we can determine the desired acceleration in the sagittal plane for all times throughout the gait cycle, we can implement a continuous control system.

## 4.6 Zero moment point and momentum of the system

In the walking robotics community, Zero Moment Point (ZMP), which was first introduced by (Vukobratovic et al., 1970), is a key concept to discuss the tip-over stability and gait control of a robot. Fig. 5 is a schematic drawing to explain ZMP. Point O is the center of gravity (COG) of the entire robot. Let vector r be a position vector from an arbitrary point on the ground P to the point O, and vector \(l_i\) be a position vector from the point P to each ground contact point of the limbs. For this model, the following dynamic equilibrium hold true

```
\(P_p = \sum L_{exi} + Mg\) (30)
```

```
\(\dot{L}_p = n_p \times r \times P_p + \sum (l_i \times f_{exi})\) (31)
```

where \(P_p\) and \(L_p\) are linear and angular momentum around point P, and M is the total mass of the robot. The ZMP is a position P at which the component of moment \(n_p\) around the horizontal axes, \(n_{px}\) and \(n_{py}\), becomes zero. The robot is stable if the ZMP stays inside a polygon formed by ground contact points of the limbs. Otherwise the robot starts tipping over.

Gait generation and motion control algorithms for walking robots have been developed based on this concept. In addition, an advanced planning and control algorithm with a special attention to the kinetic momentum has been proposed recently (Kajita et al., 2003).

![](img/0d4685a922a097ef5678003d775e0a5f_335_0.png)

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

## 4.7 Generalized control algorithm

Since walking is a continuous and cyclic process, we can consider two main types of control systems, a closed-loop control system and an event driven control system (Fig. 6). A general closed-loop system for controlling the continuous process of the walking gait can be considered. However, since the positioning of the end tip itself can be modeled as a discrete process, we use an event driven control system to identify the existence of such states and modify the closed-loop control depending upon the current state of the system. Given a motion command (a vector \(\dot{X}\)), the motion planning and control algorithm to move in the commanded direction and magnitude is carried out in the following way:

- 1. Use the gait planner presented in (Chacin & Yoshida, 2006) to plan the complete set of limb motions to move in the desired direction.
- 2. At time \(t\), compute link positions and velocities, recursively from link 0 to \(n\).
- 3. Set accelerations \(\ddot{x}_b\) and \(\dot{\phi}\) to zero, and external forces \(F_b\) and \(F_{ex}\) to zero, then compute the inertial forces recursively from link \(n\) to 0. The resultant forces on the coordinates \(x_b\) and \(\phi\) are equal to the non-linear flows \(c_b\) and \(c_m\), respectively.
- 4. Plan the end point trajectory of each limb \(\dot{x}_{exi}\) using the kinematics in Subsec. 4.6, so that ZMP satisfies the stability condition. Then obtain the end point velocity \(\dot{x}_{ex}\) along the trajectory.
