also two types of message handlers: *friend management message handlers* and *event management message handlers*.

The friend management message handlers include three types of messages: (1) a `sendFriendReq(Agent)` message handler that takes care of adding an agent to the set of unconfirmed friends and requesting friendship, (2) a `friendReg(Agent)` message handler that receives a friendship request from another agent, and (3) a `removeFriend(Agent)` message handler that ends the friendship.

The event management message handlers include five types of messages: (1) a `publishEvent(String)` message handler to publish a new event containing a string in the agent's own space, (2) a `publishEvent(String, Agent)` message handler to publish a new event in a friend agent's space, (3) a `sendEvent(Event)` message handler to broadcast an event to all the agents' friends, (4) a `receiveEvent(Event)` message handler to receive an event from a friend and add it to the receiver's space, and (5) a `printSpace()` message handler to display all the agent's space events in the console.

An *Event* has a unique publisher agent, and a unique agent's space that it belongs to, as well as a *String* content. The event's `publish()` message handler takes care of broadcasting the event to its space, the space owner's friends and the publisher's friends. Finally, the event's `print()` message handler displays the event in the console.

# 11.3 Implementation in the Pict Programming Language

In this section, we illustrate the use of the Pict programming language in developing the social networking example.

# 11.3.1 Types and Auxiliary Functions

The user-defined types and some auxiliary functions to be used in this social networking example application can be placed in a separate file, which we will call `types.pi`. Figure 11.2 describes these types. The *Event* and *Agent* types are records that contain fields corresponding to the exported operations on elements of the data type. For example, the *Event* type includes operations to publish an event, to print the event's information to the console, as well as utilities to get the event state components. These data types closely follow the design presented in section 11.2. Notice that the types are *recursive* since we want to be able to refer to these types in the signatures of some of the operations that implement their functionality. For example, to publish an event, we want to pass a reference to the event itself to the event publisher and to the agent in whose space the event is being published.