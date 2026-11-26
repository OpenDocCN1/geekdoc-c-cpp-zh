$w_i = -\frac{\partial U}{\partial p_i}$ (2)

where, $U$ denotes the total potential energy of the object

![](bbox=[0.25, 0.19, 0.75, 0.38])

Fig. 2. Schematic of the robotic fingers manipulating a deformable object

![](bbox=[0.2, 0.44, 0.8, 0.7])

Fig. 3. Model of a deformable object with interconnected mass-spring-damper

# 5. Framework for optimal contact locations

We develop an optimization technique that satisfies the force closure condition for three fingers planar grasp. The resultant wrench for the contacts of three robotic fingers is given by

$w = \sum_{i=1}^3 f_i(n_i), (\forall w \in \Re^3) (\exists f_i \ge 0, 1 \le i \le 3)$ (3)