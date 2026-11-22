State diagrams have very few elements. The basic elements are rounded boxes representing the state of the object and arrows indicating the transition to the next state. The activity section of the state symbol depicts what activities the object will be doing while it is in that state (Fig. 24.13).

![](bbox=[0.353, 0.13, 0.646, 0.245])

Fig. 24.13 State diagram.

All state diagrams begin with an initial state of the object. This is the state of the object when it is created. After the initial state, the object begins changing states. Conditions based on the activities of an object can determine the transition of an object to the next state (Fig. 24.14).

![](bbox=[0.33, 0.37, 0.669, 0.615])

Example 24.14 Beginning of a state diagram.

The following example shown in Fig. 24.15 is a state diagram for an Order object. When the object enters the Checking state, it performs the activity “check items.” After the activity is completed, the object transitions to the next state based on the conditions [all items available] or [an item is not available]. If an item is not available, the order is cancelled. If all items are available, then the order is dispatched. When the object transitions to the Dispatching state, the activity “initiate delivery” is performed. After this activity, the object transitions again to the Delivered state.

State diagrams can also show a superstate of the object. A superstate is used when many transitions lead to a certain state. Instead of showing all of the transitions from each state to the redundant state, a superstate can be used to show that all of the states inside the superstate can be in transition to the redundant state. This helps make the state diagram easier to read. The diagram