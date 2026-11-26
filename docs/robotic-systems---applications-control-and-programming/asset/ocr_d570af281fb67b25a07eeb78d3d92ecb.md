Based on this brief literature review in the following section particular properties as well as design aspects of parallel robots are introduced. Subsequently, requirement management for reconfigurable robots is introduced in section 4. Further considerations will also focus on offline and online reconfiguration. Here, the use of adaptive machine elements as well as system inherent reconfigurations are considered.

# 3. Parallel robotic systems

Parallel robots constitute a special class of robotic systems mainly for industrial applications. The characteristic property of parallel robots, in comparison to their serial counterparts is the closed-loop kinematic chain referring to the kinematic structure. The constructive advantage of this robot architecture is the possibility to assemble the drive near the frame, which implicates very low moving masses. This specific design leads to several significant benefits in the robots’ performance, such as high stiffness and high dynamic properties. Due to these aspects, parallel robots are employed for an increasing amount of handling and assembly tasks [Merlet (2001)]. The most famous example of a parallel kinematic structure is the Delta robot of Clavel (1991) (see Figure 3). Here, a four DoF Delta robot is shown, where three translational DoF are provided by the rotary drives mounted at the frame. The load transmission is carried out by the three close-loop chains, where the constant orientation of the end-effector platform is provided by the parallelogram structure in the mechanism. The middle axis offers an additional rotary DoF by the application of a length variable connecting shaft.

![](bbox=[0.335, 0.443, 0.664, 0.632])

Fig. 3. Delta structure as famous example for parallel robotic systems.

The rather low market penetration of parallel robots (except the Delta kinematic) is reasoned by specific drawbacks. The unfavorable workspace-to-installation space ration in comparison to serial robots is the main aspect. Furthermore, the presence of diverse singularities within the workspace, which lead to a degeneration of the robots’ manipulability. In addition, these singularities result in challenging tasks in control design. In Park (1998) singularities are classified as

+   1. configuration space singularities at the boundaries of configuration space
+   2. actuator singularities, where the DoF of the robot varies
+      (a) degenerate types: links can be moved, even if the actuators are locked
+      (b) nondegenerate types: internal forces are generated