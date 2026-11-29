checkbox next to Automatic Rule Based on Sequence Player in State , and set the Duration under Blend Settings to 0.4. This will transition between States when the animation for Jog_Fwd_Stop is 40% complete. In addition, we want to make sure we are not accelerating, so hover your mouse over the border of the JogStop State, drag out and connect another arrow to the Idle State.

![](bbox=[0.29, 0.26, 0.7, 0.47])

# Figure 7.39: A Second Transition Rule

Make sure you select the new transition rule icon you can be certain if the Automatic Rule Based on Sequence Player in State checkbox is unchecked in the Details panel.

+   9. For this second transition rule, double-click its circle icon, right-click and search for “is accelerating,” and select Get Is Accelerating , and connect it to Can Enter Transition , as in the following figure.

![](bbox=[0.29, 0.69, 0.7, 0.75])

# Figure 7.40: Transition Rule between the JogStop State and the Idle State

You may be wondering why we would want to ensure that we are accelerating when transitioning from the JogStop to the Idle State. The truth is that the acceleration vector for an object will be non-zero if the object's velocity is changing. That's the definition of acceleration : the change in an object's velocity. So if an object is sitting still, or the