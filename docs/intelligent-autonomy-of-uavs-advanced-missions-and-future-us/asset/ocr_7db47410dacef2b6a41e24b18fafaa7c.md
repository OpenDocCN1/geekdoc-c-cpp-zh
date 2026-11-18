+   1. The lower F-LOA configuration contains sufficient information for the operator to generate solutions and make decisions to address perturbation events.

+   2. Alternatively, the higher F-LOA configuration presents information reflecting on the F-LOA of the UAV, allowing the operator to interpret solutions and decisions generated autonomously, and decide whether to veto them from this decision.

F-LOA is used to describe how autonomous a specific functional sub-system of a UAV is, rather than the entire UAV entity described by levels of autonomy [15].

# 2.2.2 Decision making

One challenge facing coordination and deployment of UAVs is the amount of human involvement needed to carry out a successful mission. Currently, control and coordination of UAVs typically involves multiple operators to control a single agent. Operators are less involved in direct manual control of systems, but more involved in the higher levels of planning, decision making and remote operations.

Definition 21 Decision making is the UAS ability to select a course of actions and choices among several alternative scenarios based on available analysis and information. The decisions reached are relevant to achieving assigned missions efficiently and safely. Decision making processes can differ in type and complexity ranging from low- to high-level decision making. Trajectory generation, path planning and mission planning are part of decision making processes.

Another taxonomy is the human-automation collaboration taxonomy. It employs information processing flow model and concentrates on decision making. Dynamic decision making takes into account the state of the environment, situation awareness, decision making and performance of actions [14].

# 2.2.2.1 Human impact

Definition 22 The human supervisory control (HSC) is the process by which a human operator intermittently interacts with a computer, receiving feedback from and providing commands to a controlled process or task environment.

HSC in UAV operation is hierarchical. The innermost loop represents the basic guidance and motion control, which is the most critical loop that must obey physical laws of nature such as aerodynamic and flight envelope constraints for UAVs. In this loop, operator actions are focused only on the short term and local control (keeping the aircraft in stable flight), and generally human