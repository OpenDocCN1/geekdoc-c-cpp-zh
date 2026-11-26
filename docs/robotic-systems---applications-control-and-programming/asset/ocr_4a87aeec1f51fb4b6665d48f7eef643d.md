**Computation** provides the functionality of an entity and can be implemented in different ways (software and/or hardware). Computation activities require communication to access required data and to provide computed results to other entities.

**Communication** exchanges data between entities (ranging from hardware devices to interfaces for real-world access over software entities to user interfaces etc.).

**Configuration** comprises the binding of configurable parameters of individual entities. It also comprises the binding of configurable parameters at a system level like, for example, connections between entities.

**Coordination** is about when is something being done. It determines how the activities of all entities in a system should work together. It relates to orchestration and resource management.

According to (Björkelund et al., 2011), this is in line with results published in (Delamer & Lastra, 2007; Gelernter & Carriero, 1992; Lastra & Delamer, 2006) although variations exist which split configuration (into connection and configuration) or treat configuration and coordination in the same way (Andrade et al., 2002; Bruyninckx, 2011). It is important to recognize that there are cross-cutting concerns like quality of service (QoS) that have instantiations within the above dimensions of concerns. Facets of QoS for computation can manifest with respect to time (best effort computation, hard real-time computation) or anytime algorithms (executed relationship between assigned computing resources and achieved quality of work). Facets of QoS for communication are, for example, response times, latencies and bandwidth.

It is also important to recognize that various concerns need to be addressed at different stages of the lifecycle of a system and by different stakeholders. For example, configuration is part of the design phase (a component developer provides dedicated configurable parameters, a system integrator binds some of them for deployment) and of the runtime phase (the task coordination mechanism of a robot modifies parameter settings and changes the connections between entities according to the current situation and task to fulfill).

It is perfectly safe to say that robotics should take advantage from insights and successful approaches for complexity handling readily available in other but similar domains like, for example, automotive and avionics industry or embedded systems in general. Instead, robotics often reinvents the wheel instead of exploiting cross-fertilization between robotics and communities like software engineering and middleware systems. The interesting question is whether there are differences in robotics compared to other domains which hinder roboticists from jumping onto already existing and approved solutions. One should also examine whether or not these solutions are tailorable to robotics needs.

# 2.2 Specifics in robotics

The difference of robotics compared to other domains like automotive and avionics is neither the huge variety of different sensors and actuators nor the number of different disciplines being involved nor the diversity of hardware-platforms and software-platforms. In many domains, developers need to deal with heterogeneous hardware devices and are obliged to deploy their software on computers which are often constrained in terms of memory and computational power.

We are convinced that differences of robotics compared to other domains originate from the need of a robot to cope with open-ended environments while having only limited resources at its disposal.