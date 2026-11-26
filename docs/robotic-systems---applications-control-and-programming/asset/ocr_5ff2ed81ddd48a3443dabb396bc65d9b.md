![](bbox=[0.13, 0.1, 0.87, 0.46])

# Fig. 6. Gait planner detail

+   ⑤ Considering the friction cone estimation (Chacin, 2007) and the contact stability conditions shown by Equation 25, determine the robot base motion $\dot{x}_b$ by
+   \[
+   \begin{bmatrix} \dot{x}_b \ \dot{\phi} \end{bmatrix} = H^{-1} \left\{ \begin{bmatrix} F_b \ \tau \end{bmatrix} + J^T F_{ex} - \begin{bmatrix} c_b \ c_m \end{bmatrix} \right\}
+   \]

+   ⑥ Calculate the joint velocity of the limbs $\dot{\phi}$ by Equation 2, using $\dot{x}_b$, and $\dot{x}_{ex}$ while considering Equation 29; change the state of the control system. If necessary, adjust $\vec{x}$ to maintain the force vectors bounded within the friction cones.

+   ⑦ Adopt the new contact configuration to release the support contacts and apply a permissible contact force at the new contact points. Dynamic exploration can be applied to reduce the surface position/orientation uncertainties. Change the state of the control system.

+   ⑧ Control the joints along with the solution from ⑥ to move the body. Verify if the goal position $\vec{X}$ has been reached; if it has not, then repeat.

One difference of this algorithm with respect to conventional ones is the consideration of momentum of the robot in (3). Without this step, the obtained joint motion may have errors from the originally planned end point trajectory, thus may not satisfy the stability condition. Conventionally, a feedback control may be employed to correct these errors. But using Equation 33 in (3), the error can be compensated in advance.