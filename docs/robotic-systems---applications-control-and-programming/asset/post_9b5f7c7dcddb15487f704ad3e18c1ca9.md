
range of insertion speed higher than 40mm/s (60mm/s or 80mm/s). The conclusion based on this fact is that insertion speed can be divided into two regions with different insertion parameters.

It can be concluded that the average maximum insertion force was less than 45N for moderate speed range (insertion speed 40mm/s and stylet speed 30mm/s, 16 needles in the stage) and 32N for high speed range (insertion speed greater than 40mm/s and stylet speed 50mm/s, 16 needles in the stage). Insertion time per seed was 5-8 seconds. Planned delivery time for high speed range was 8min and 12min for moderate speed range.

The summary of conclusion is as follows. It was observed that more needles were inserted together force value was higher. However, when 8 and 16 needles were inserted in the same time maximum insertion force did not change. Furthermore, force did not change significantly in the range of insertion speed higher than 40mm/s. Consequently, insertion speed range can be divided into two regions with different insertion parameters. Preliminary results reveal that MIRAB is efficacious for delivering seed accurately. MIRAB can potentially be used for image-guided robotic brachytherapy.

![](img/0d4685a922a097ef5678003d775e0a5f_105_0.png)

Fig. 9. a) Insertion force for different number of needles installed on the template stage, for insertion speed of 40mm/s. b) Insertion force for different number of needles installed on the template stage, for insertion speed of 80mm/s. c) Insertion force for different insertion speed; 8 needles inserted in the same time d) Insertion force for different insertion speed; 16 needles inserted in the same time

## 3. Robotic systems for real-time tumor tracking

Respiratory and cardiac motions induce displacement and deformation of the tumor-volumes in various internal organs. To accommodate this undesired movement and other errors, physicians incorporate a large margin around the tumor to delineate the Planning Target Volume (PTV), so that the Clinical Target Volume (CTV) receives the prescribed radiation dose under any scenario. Consequently, a large volume of healthy tissue is irradiated and sometimes it is difficult to spare critical organs adjacent to the tumor, (Buzurovic et al., 2010b,c).

In this section we described a novel approach to the 4D Active Tracking and Dynamic Delivery (ATDD) incorporating tumor motion prediction technique. The proposed algorithm can predict the tumor position and the robotic systems are able to continuously track the tumor during radiation dose delivery. Therefore a precise dose is given to a moving target while the dose to nearby critical organs is reduced to improve patient treatment outcome. The efficacy of the proposed method has been investigated by extensive computer simulation. (Buzurovic et al., 2010.d, 2011.a). Recently, several research groups are investigating various aspects of tumor tracking and developing tools to deliver precise dose to moving target-volumes, (Ozhasoglu and Murphy, 2001), (Keall et al., 2006.a), (Bencherif et al., 2006), (Vedam et al., 2004), (Shar et al., 2004), (Schweikard et al., 2000), (Kamino et al., 2006), (D’Souza & McAvoy, 2006), (Keall et al., 2006.b), (D’Souza et al., 2005), (Chung et al., 2006), (Podder et al., 2007, 2008), (Buzurovic et al., 2010.d, 2011.a). Generally, commonly practiced methods for compensating target/tumor motion can be structured as: (i) breath-hold techniques, (ii) gating techniques, and (iii) ATDD. The ATDD is the most effective technique, but it is the most challenging one. The ATDD can be accomplished in three different ways: (1) using the multi-leaf collimator (MLC), (2) using the treatment couch, and (3) using the MLC and the couch simultaneously. However, each of them has its own unique limitations. For instance, MLC gating technique using internal fiducials requires kilovoltage x-ray which delivers unwanted radiation dose to the patient, and additionally gating suffers from severely low duty-cycle (only 30%–50%) and intensity modulated radiation therapy (IMRT) efficiency (only 20%–50%); all these lead to a 4- to 15-fold increase in delivery time over conventional treatment, (Keall et al., 2006.a). Therefore, it is of tremendous clinical interest if the radiation beam can be delivered with higher duty-cycle (or almost continuously) while compensating for the target movement without exposing the patient to kilovoltage x-ray.

In the following part we present developed dynamic equations of motion HexaPOD robotic couch. We applied the similar approach to one standard 3DOF robotic couch for radiation treatment (Buzurovic et al., 2010.d). In addition, we presented the control approach and prediction module which is capable of compensating time delay of the mechanical system. For system dynamics, we used energy based Lagrangian formulation. The Lagrangian function of dynamic systems can be expressed as:

L = Kinetic energy (K) - Potential energy (P) (12)

Thus, the general form of dynamic equations is where, \(q \in R^n\) is the vector of generalized coordinates, and \(\tau\) is the generalized force (or torque) applied to the system through the actuators. The dynamical behavior of a 6DOF robotic couch, has been investigated. Proposed approach is explained below.

### 3.1 Parallel robotic platform

The HexaPOD is a special type of Stewart Platform, i.e., a parallel robotic manipulator. The parallel robotic mechanism consists of a rigid body top plate, or mobile plate, connected to a fixed base plate and is defined by at least three stationary points on the grounded base connected to six independent kinematic legs. Typically, the six legs are connected to both the base plate and the top plate by universal joints in parallel located at both ends of each leg. The legs are designed with an upper body and lower body that can be adjusted, allowing each leg to be varied in length as in Fig. 10.

![](img/0d4685a922a097ef5678003d775e0a5f_107_0.png)

Fig. 10. HexaPOD robotic couch, a) External isometric view with moving coordinate system, b) External schematic view with fixed coordinate system, c) Schematic of the leg

In this study, we have used the following notations for modeling the HexaPOD, i.e. the Stewart platform. Referring to figure 2 we have assigned an inertial frame (X,Y,Z) at the center O of the lower platform, i.e. the BASE, and assigned another moving coordinate system (x,y,z) at the center of the top plate, i.e. the TOP. The BASE frame is assigned and called as fixed frame and the TOP frame is moving and is called as moving frame.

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

where C() = cos(), and S() = sin(). This definition of the orientation not only provides us with a clear physical meaning but also avoids violating the one-to-one relationship between the system configuration and the values of Xp-o, which may cause the Jacobian matrix to lose its rank, even if the system is not in a singular configuration. Thus, the position and orientation of the upper platform is specified by the Cartesian coordinate system as $X_{p-o} = [p_x, p_y, p_z, \alpha, \beta, \gamma]^T$:

Now, the dynamic equations in Cartesian-space (or task-space) are expressed as:

```
$M(X_{p-o})\ddot{X}_{p-o} + V_m(X_{p-o}, \dot{X}_{p-o})\dot{X}_{p-o} + G(X_{p-o}) = J^T(X_{p-o})F_m$ (15)
```

where, $F_m = (f_1, f_2, f_3, f_4, f_5, f_6)^T$ is the vector of forces applied by the actuators of the legs, J is the full system Jacobian matrix. For convenience, we divide the HexaPOD robotic couch into two subsystems: the upper platform (TOP) and the six legs. Fig. 10. We compute the kinetic energy and potential energy of these subsystems and then derive the global dynamic equations.

```
$K_{up} = K_{up(trans)} + K_{up(rot)} = \frac{1}{2}m_{l8}(\dot{p}_x^2 + \dot{p}_y^2 + \dot{p}_z^2) + \frac{1}{2}\Omega_{up(rot)}^T J \Omega_{up(rot)}$ (16)
```

is an expression for kinetic energy of the upper platform. Potential energy of the upper platform:

```
$P_{up} = m_{l8}g P_z$ (17)
```

### Kinetic energy of the legs:

```
$K_{L_i} = \frac{1}{2}(m_1 + m_2)[h_i V_{T_i}^T V_{T_i} - k_i V_{ji}^T(u_i)u_i^T V_{ji}]$ (18)
```

where, $L_i$ is the length of the leg at the current configuration, $(m_1+m_2)$is the mass of the leg, $V_{T_i}$ is the velocity of the leg, and :

```
$h_i = (\frac{\dot{l}}{L_i} + \frac{m_2}{m_1 + m_2})^2, \dot{l} = \frac{\delta h_i - 1}{2} \frac{m_1 l_2}{m_1 + m_2}, k_i = h_i - (\frac{m_2}{m_1 + m_2})^2$ (19)
```

### Potential energy of the legs:

```
$P_{legs} = (m_1 + m_2)g \sum_{i=1}^{6} [ (\frac{1}{L_{2i}} + \frac{1}{L_{1-i}}) + \frac{2m_2}{m_1 + m_2} ] (p_z + Z_{T_i})$ (20)
```

where, $Z_{T_i} = [0 \ 0 \ 1] | R_y(\gamma)^T R_x(\beta)^T R_x(\alpha)^T | GT_{(inf)} ) : GT_{(inf)} )$ is obtained from the geometry of the platform. Substituting the expression from equation (15)-(20) into equations (12), and (13), we can obtain the dynamic equations for the HexaPOD (leg plus top platform). Recalling equation (15), more precisely it can be written,

```
$M(X_{p-o}) = M_{up} + M_{legs} \ V_m(X_{p-o}, \dot{X}_{p-o}) = V_{m_{up}} + V_{m_{legs}} \ G(X_{p-o}) = G_{up} + G_{legs}$ (21)
```
