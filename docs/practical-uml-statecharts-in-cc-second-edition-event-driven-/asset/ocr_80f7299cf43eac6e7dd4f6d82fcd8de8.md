![](bbox=[0.135, 0.115, 0.885, 0.355])

Figure 4.3: The inheritance tree of the calculator HSM with the nested initial transitions.

Figure 4.3 shows the inheritance tree of the states comprising the calculator statechart. The UML specification requires that higher-level states must be entered before entering lower-level states. Unfortunately, this is exactly the opposite order to the natural direction of navigation through the state handlers denoted by the behavioral inheritance arrow in Figure 4.3. As you recall from Section 4.4, a hierarchical state-handler function provides the superstate, so it's easy to traverse the state hierarchy from lower- to higher-level states. Although this order is very convenient for the efficient implementation of the most frequently used QHsm_dispatch() function, entering states is harder.

The solution implemented in QEP is to use a temporary array path[] to record the exit path from the target state of the initial transition without executing any actions (see Figure 4.4). This is achieved by calling the state handlers with the reserved

![](bbox=[0.175, 0.735, 0.865, 0.865])

Figure 4.4: The use of the path[] array to enter the target state configuration in the correct order.