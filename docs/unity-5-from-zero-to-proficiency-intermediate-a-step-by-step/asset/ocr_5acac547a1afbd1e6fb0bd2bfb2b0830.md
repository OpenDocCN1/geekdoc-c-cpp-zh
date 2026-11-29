+   • From HIT to SHOOT: withinArmsReach=false && lowHealth = false.
+   • From SHOOT to FOLLOW_PLAYER: no conditions. This means that the state FOLLOW_PLAYER will be reached after the animation for the state SHOOT is complete.

After performing these changes, the Animator window should look as follows.

![](bbox=[0.12, 0.21, 0.83, 0.47])

Figure 5-45: The Animator controller with an additional state

After creating these states and transitions, we just need to modify the code for the script ControlNPCFSM:

+   • Please open this script ControlNPCFSM.
+   • Add the following code within the Update method just after the code that deals with the state ATTACK_CLOSE_RANGE.