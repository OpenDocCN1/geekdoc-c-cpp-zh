```
for (int i = 0; i < IK_NUMBER_OF_JOINTS; ++i) {
    _JointAngles[i] = Vector3Add(_JointAngles[i], Vector3Scale(_
DeltaAngles[i], IK_LEARNING_RATE));
}
_JointAngles[0] = _BestJointAngles[0];
_JointAngles[1] = _BestJointAngles[1];
}
```

In the sample code for the InverseKinematics function, we didn't explicitly transpose the matrix. Instead, we directly calculated the delta angles from the array, as we already know the formula to obtain the result without needing to perform the transpose operation.

Refer to the following formulas for a clearer understanding of the calculation details for the rotation angles of each joint:

+   • First joint:
+   
+     Δθx1 = j11 * errorx + j21 * errory + j31 * errorz
+   
+     Δθy1 = j12 * errorx + j22 * errory + j32 * errorz
+   
+     Δθz1 = j13 * errorx + j23 * errory + j33 * errorz

+   • Second joint:
+   
+     Δθx2 = j14 * errorx + j24 * errory + j34 * errorz
+   
+     Δθy2 = j15 * errorx + j25 * errory + j35 * errorz
+   
+     Δθz2 = j16 * errorx + j26 * errory + j36 * errorz

For the remaining implementation details, please refer to the source code in Demo08.cpp. It primarily consists of the mathematical computations and logic needed to control the robotic arm and the visualization. This demo code can easily be adapted for more complex 3D configurations by adjusting the number of joints, joint limits, or constraints.