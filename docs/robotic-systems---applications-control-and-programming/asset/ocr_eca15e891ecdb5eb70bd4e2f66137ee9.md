\(\forall t \in [t_{j-1}, t_j] \Rightarrow q_{ij} = a_{ij} + b_{ij}t + c_{ij}t^2 + d_{ij}t^3 \text{ for } i=1, \dots, dof \text{ (}dof\text{ being the degrees of freedom of the robot) and } j=1, \dots, m-1 \text{ (}m\text{ is the number of the robot configuration)}\)

To ensure motion continuity between configurations, the following conditions associated to the given configurations are considered.

+   • Position: it gives a total of (2dof (m-1)) equations:
+   
+   \(q_{i_j}(t_{j-1}) = a_{ij} + b_{ij}t_{j-1} + c_{ij}t_{j-1}^2 + d_{ij}t_{j-1}^3 \quad (6)\)
+   
+   \(q_{i_j}(t_j) = a_{ij} + b_{ij}t_j + c_{ij}t_j^2 + d_{ij}t_j^3 \quad (7)\)

+   • Velocity: for each interval the initial and final velocity is zero, the velocity condition gives place to (2dof) equations:
+   
+   \(\dot{q}_{i_j}(t_0) = 0 \quad (8)\)
+   
+   \(\dot{q}_{i_m}(t_m) = 0 \quad (9)\)
+   
+   When passing through each configuration, the final velocity of the previous configuration should be equal to the initial velocity of the next configuration, leading to (dof (m-2)) equations
+   
+   \(\dot{q}_{i_j}(t_j) = \dot{q}_{i_{j+1}}(t_j) \quad (10)\)

+   • Acceleration: For each intermediate configuration, the final acceleration of the previous configuration should be equal to the initial acceleration of the next configuration, giving rise to (dof(m-2)) equations:
+   
+   \(\ddot{q}_{i_j}(t_j) = \ddot{q}_{i_{j+1}}(t_j) \quad (11)\)

In addition, the minimum time trajectory must meet the following constraints:

+   • Maximum torque on the actuators,
+   
+   \(\tau_i^{min} \le \tau_i(t) \le \tau_i^{max} \quad \forall t \in [0, t_{min}], i = 1 \dots dof \quad (12)\)

+   • Maximum power on the actuators,
+   
+   \(P_i^{min} \le P_i(t) \le P_i^{max} \quad \forall t \in [0, t_{min}], i = 1 \dots dof \quad (13)\)

+   • Maximum jerk on the actuators,
+   
+   \(q_i^{jerk min} \le \dddot{q}_i(t) \le q_i^{jerk max} \quad \forall t \in [0, t_{min}], i = 1 \dots dof \quad (14)\)

+   • Consumed Energy,
+   
+   \(\sum_{j=1}^{m-1} \left( \sum_{i=1}^{dof} \mathcal{E}_{ij} \right) \le E \quad (15)\)