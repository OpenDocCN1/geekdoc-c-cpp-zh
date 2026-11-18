+   1. Determining optimal deployment locations for the ground vehicles that will serve as depots for deliveries, and

+   2. Solving a vehicle routing problem to determine trajectories for the delivery rotor-craft along the locations of aid requests, which includes determining the cargo of each UAV in each sortie.

Control over the UAVs can be changed from the autonomous way-point following to manual control with a mobile device. By allowing an emergency responder to seize control over the UAV, it can be guided in and landed based on human sensory information and situational awareness. During the operation, the UAVs communicate information back to the mission command and control center [65].

# 2.6.2 Mission specificity

To define a wide array of UAV missions, a generic ontology for UAV missions has to be developed. Ontology can be viewed as content theory that focuses on properties and relationships among objects from a specific domain, acting as a body of knowledge that is based on a vocabulary used to describe the domain [39]. An ontology is shared knowledge.

Definition 63 Ontology is a tuple (S, A) where S is the vocabulary (or signature) of the ontology and A is the set of ontological axioms specifying the intended domain vocabulary. The signature S is broken down into three sets:

+   1. The set of concepts (C)

+   2. The set of relations (R)

+   3. the set of instances (I)

Ontology engineering for UAVs is at a crossroads, since experts from different fields bring their own language, practice and methodology to create and store knowledge in order to create ontologies. Any UAV mission can be depicted as a combination of points and paths. A database contains the flight profile for each point/path segment such as height, speed, and loiter times. Moreover, missions can be repeated at intervals and feature a priority value [74]. The formalization of a multi-UAV mission can be specified using high-level concepts. The motivation to develop a new language that could aggregate mission information derives from the development of a framework for coordination methodologies among agents representing heterogeneous vehicles. In order to specify the mission to be performed, a mission description language (MDL) expresses several kinds of missions, their description and specific characteristics. The language should be easily readable, by both machine and humans and independent of the system being used; also, several concepts must be included, representing the possible multiple phases of a mission, the targets, requirements, etc. The language should be flexible enough to describe