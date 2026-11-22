Many times the deployment and component diagrams are combined into one physical diagram. A combined deployment and component diagram combines the features of both diagrams into one diagram.

The deployment diagram contains nodes and connections (Fig. 24.19). A node usually represents a piece of hardware in the system. A connection depicts the communication path used by the hardware to communicate and usually indicates a method such as TCP/IP.

![](bbox=[0.26, 0.18, 0.73, 0.48])

Fig. 24.19 Deployment diagram.

The component diagram contains components and dependencies. Components represent the physical packaging of a module of code. The dependencies between the components show how changes made to one component may affect the other components in the system. Dependencies in a component diagram are represented by a dashed line between two or more components. Component diagrams can also show the interfaces used by the components to communicate to each other.

The combined deployment and component diagram (Fig. 24.20) gives a high-level physical description of the completed system. The diagram shows two nodes which represent two machinescommunicating through TCP/IP. Component2 is dependent on Component1, so changes to Component2 could affect Component1. The diagram also depicts Component3 interfacing with Component1. This diagram gives the reader a quick overall view of the entire system.