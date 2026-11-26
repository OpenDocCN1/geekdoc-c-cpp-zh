where, $f_i^t(k)$ and $f_i^p(k)$ are the PCs' outputs at trajectory and plant sides of the controller ports, respectively: $f_i^t(k)$ and $f_i^p(k)$ are the modified outputs at trajectory and plant sides of the controller ports, respectively.

# 7. Simulation and discussion

We perform extensive simulations of positioning an internal target point to a desired location in a deformable object by external robotic fingers to demonstrate the feasibility of the concept. We discretize the deformable object with elements of mass-spring-damper. We choose m=0.006 kg for each point mass, k=10 N/m for spring constant and c=5 Ns/m for damping coefficient. With this parameter set up, we present four different simulation tasks.

# Task 1:

In Task 1, we present the optimal contact locations of various objects using three robotic fingers such that an internal target point is positioned to the desired location with minimum force. The optimal contact locations are computed using Equation (6) as shown in Figures 6 to 8. In these figures, the base of the arrow represents the initial target location and the arrow head denotes the desired location of the target point. The contact locations are depicted by the bold red dots on the periphery of the deformable object. Note that in determining the optimal contact locations, we introduced minimum angle constraints between any two robotic fingers to achieve a physically realizable grasping configuration.

![](bbox=[0.25, 0.48, 0.45, 0.62])

![](bbox=[0.55, 0.48, 0.75, 0.62])

![](bbox=[0.25, 0.66, 0.45, 0.8])

![](bbox=[0.55, 0.66, 0.75, 0.8])

Fig. 6. Optimal contact locations ($	heta_1, 	heta_2, 	heta_3$): (a) 59.98°, 204.9°, 244.9°; (b) 14.96°, 159.9°, 199.9°; (c) 7.54°, 182.54°, 327.54°; and (d) 48.59°, 88.59°, 234.39°