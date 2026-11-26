The dynamic equations of motion for HexaPOD robotic couch have been discussed above. These equations are essential in developing our proposed dynamics-based coordinated control system. In the following part it can be seen that the speeds for tracking are slow. However, it was necessary to use dynamical model approach to fulfill strong requirements regarding the tracking accuracy. Since the tracking is impaired with a real-time radiation delivery, it was of the significant importance to have accurate model and to decrease possibilities for inaccurate radiation delivery during tracking.

# 3.2 Control and prediction

To track the tumor trajectory for optimal dose delivery to the CTV while sparing normal tissue, we propose PID control for HexaPOD parallel robotic platform. The basic goal of the controller was to specify the desired trajectory of the couch for all tumor positions. Block diagram of the decentralized coordinated dynamics-based closed-loop control strategy for HexaPOD robotic couch using prediction module PM, controller C and robotic couch T, is presented in Fig.11.

![](bbox=[0.11, 0.37, 0.89, 0.52])

Fig. 11. Control schema for parallel robotic platform

By taking this approach it is possible to compare the dynamical behavior of the one of the most suitable system for 4D tracking. In the proposed approach, the trajectories of the tumor motion in the x, y and z directions were obtained from the 4D Computer Tomography (CT) data of real patients. These task-space trajectories were used to generate joint-space motion trajectories for the robotic systems. Referring Fig. 11, we have denoted the following parameters: X_mot is raw data of the tumor motion. X_in is the input into the prediction module (PM). Output of the PM is predicted value of the tumor motion X_d. Dynamic-based controller is denoted by C. Robotic couch is denoted by T. Input to the T module are desired forces values and output is the motion of the robotic table, denoted by X_gpr which compensate tumor motion.

# 3.2.1 Dynamic-based controller

To implement the proposed algorithms, we have used a PID control scheme. Dropping the subscripts, we can rewrite equation (21) as

```
M(X)\ddot{X} + \xi(X, \dot{X}) = \mathfrak{S}, \quad (22)
```

where, \xi(X, \dot{X}) = V(X, \dot{X}) + G(X), and \mathfrak{S} = J^T(X_{pr})F_{in}. Now, the computed torque can be written as follows: