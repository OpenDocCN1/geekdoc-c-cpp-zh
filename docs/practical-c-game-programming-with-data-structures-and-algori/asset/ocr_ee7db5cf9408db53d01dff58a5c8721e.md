![](bbox=[0.168, 0.082, 0.832, 0.448])

Figure 8.9 - Using IK to simulate a robotic arm

Let's begin by exploring the Demo8c header file to understand the key variable definitions and function declarations:

+   * _JointAngles: An array that stores the two joint angles
+   * _JointLength: An array that represents the length vectors for the two joints
+   * _JacobianMatrix: An array representing the Jacobian matrix. The array has a fixed length, determined by the matrix's 3 rows (corresponding to the X, Y, and Z axes) and 3 columns (representing rotations around these axes) for each of the 2 joints.
+   * _TargetPosition: The position of the red ball, which represents the target position.
+   * _DeltaAngles: An array that stores the delta angles for the two joints.
+   * InverseKinematics: The function that applies the Jacobian transpose method to compute and adjust the two joint angles.
+   * ForwardKinematics: The function that computes the end effector position based on current joint angles.
+   * ComputeJacobinaMatrix: The function that computes and fills up the Jacobian matrix.