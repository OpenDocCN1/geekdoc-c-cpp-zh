![](bbox=[0.2, 0.1, 0.8, 0.26])

![](bbox=[0.2, 0.28, 0.8, 0.66])

Fig. 9. Boolean operations for a Case 10 set of tools to establish valid operating region

robotics domain and provide a standard methodology to write the kinematic equations of a manipulator or end-effector. Each joint in a serial kinematic chain is assigned a coordinate frame. Using the DH notation (Denavit & Hartenberg , 1955), 4 parameters are needed to describe how a frame i relates to a previous frame i − 1 as shown in Figure 10. After assigning coordinate frames the four D-H parameters can be defined as following:

+   - $a_i$ - Link length is the distance along the common normal between the joint axes
+   - $\alpha_i$ - Twist angle is the angle between the joint axes
+   - $\theta_i$ - Joint angle is the angle between the links
+   - $d_i$ - Link offset is the displacement, along the joint axes between the links