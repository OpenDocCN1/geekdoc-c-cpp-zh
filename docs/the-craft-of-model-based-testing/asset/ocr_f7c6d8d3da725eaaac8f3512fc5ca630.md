Notice the use of the “in state” language element (in(S)) to resolve the destination of transitions into the intermittent state. This is the Statechart mechanism to support communicating finite state machines (hinted at in Chapter 4).

# ## 7.4 The Continuing Problems

# ### 7.4.1 The Insurance Premium Problem

As in the other transition-based models, there is no reason to model the Insurance Premium Problem as a Statechart. (To do so would be yet another example of model overkill.)

# ### 7.4.2 The Garage Door Controller

Figure 7.7 is the finite state machine for the Garage Door Controller from Chapter 4. In Figure 7.8, the original actions are renamed as events that will be broadcast to the other orthogonal regions of the Garage Door Controller Statechart. We will borrow the notion of tokens from Petri nets to indicate which states are “active.” It is only necessary to use a token to mark the most deeply nested state because each of its super states must also be active.

| Input Events | Output Events |
| :--- | :--- |
| e1: Control signal | a1: Start drive motor down |
| e2: End of down track hit | a2: Start drive motor up |
| e3: End of up track hit | a3: Stop drive motor |
| e4: Laser beam crossed | a4: Reverse motor down to up |

![](bbox=[0.106, 0.66, 0.893, 0.88])

Figure 7.7 Finite state machine for the Garage Door Controller.