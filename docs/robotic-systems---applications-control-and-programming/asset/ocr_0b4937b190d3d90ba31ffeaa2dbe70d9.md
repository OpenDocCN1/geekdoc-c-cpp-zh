The considered failure is the blocking of the second actuator, what makes this robot an underactuated system. Having in mind the exposed manipulator, it is necessary to obtain its model; therefore we will consider that the dynamic model of a manipulator with n joints can be expressed through equation (1):

\(\tau = M(\ddot{q}) + C(q, \dot{q}) + G(q) + F(\dot{q})\) (1)

where:

+   - \(\tau\) : Vector of generalized forces (\(n\times 1\) dimension).
+   - M : Inertia matrix (\(n\times n\) dimension).
+   - C : Centrifugal and Coriolis forces vector (\(n\times 1\) dimension).
+   - q : Components of joint position vector.
+   - \(\dot{q}\) : Components of joint speed vector.
+   - G : Gravity force vector (\(n\times 1\) dimension).
+   - \(\ddot{q}\) : Joint acceleration vector (\(n\times 1\) dimension).
+   - F : Friction forces vector (\(n\times 1\) dimension).

Under friction conditions in actuator number 2, that is, it's blocking, the component 2 of equation (1) becomes a constant.

![](bbox=[0.25, 0.45, 0.75, 0.76])

Fig. 4. Scheme of the three first DOF of a redundant SCARA-type robotic manipulator

# 4. Considered controllers

Considering the hybrid nature of fault tolerant control, it is proposed an active fault tolerant control having a different control law according to the status of the robotic manipulator, _i.e._