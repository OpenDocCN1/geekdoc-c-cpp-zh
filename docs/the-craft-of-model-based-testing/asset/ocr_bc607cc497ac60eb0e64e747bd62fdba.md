![](bbox=[0.26, 0.105, 0.74, 0.385])

Figure 5.16 Possible initial marking for the producer-consumer Petri net.

makes a pancake (at m0), and David K and Paul are vying for the first pancake (at m1). Paul takes the pancake (firing t5 at step m1): Carol prepares to fry another pancake (at step m2). She fries and serves another pancake at step m3. At this point, only David K is enabled, and he takes the just-baked pancake (at step m4). In the last step (of this scenario) Carol is ready to make another pancake and Paul is still (politely) waiting.

This particular form of basic Petri nets is known as a “free choice” net, because when more than one transition is enabled, someone (the customer/ user!) chooses which transition to fire. There is extensive academic tool support for this form of Petri net execution, so this is clearly an executable specification. There are seven distinct levels of Petri net execution (see Section 5.5). Figure 5.17 is a slight change to show how marking sequences can be used. The edge from t2 to p1 is removed, and place p1 is marked with four tokens. This can be interpreted as batter sufficient for four Swedish pancakes. Now, regardless of David K and Paul consuming pancakes, Carol can only make four pancakes. After the fourth, transition t1 can never be enabled. The scenario can continue until David K and Paul finish the four pancakes, and then the net will be deadlocked.

# 5.3.2 The Windshield Wiper Controller

Table 5.3 lists the inputs and outputs, and the states for a Petri net model of the Windshield Wiper Controller. They are a repeat of the input events and actions in the finite state machine version of this problem in Chapter 4. The corresponding Petri net is shown in Figure 5.18. Look carefully at Figure 4.2 in Chapter 4—the