methodology that focuses on creating models as the main class of artifacts for software development [10]. The MDD provides guidelines, languages, methods, transformation models and tools to support the representation of requirements and subsequent transformations that allow the generation of a complete technology solution at the end of the process [11]. The Model Driven Architecture-MDA is an implementation of the MDD propused by OMG that emphasizes primarily the transformations between models, being fundamentally supported by technologies and standards maintained by the OMG as UML, MOF and XMI.

# A. Embedded systems

According to Heath [12] embedded systems are defined as systems developed to control a function or set of functions, based on microprocessors, which are not designed to be programmed as personal computers.

A branch of industrial activity that makes frequent use of embedded systems in its products is the automotive sector. An example of application of these systems are the ECU's (Electronic Control Unit) which are installed as various modules types in different locations in a car, being responsible for numerous tasks such as, electronic injection control, traction and stability control, tracking, etc. According to Bray et al. [13], it is estimated that currently, a car has about few tens of thousands of lines of coding embedded.

The development of automotive embedded systems is a fairly complex task depending mainly on the limitations mentioned above as well as the high degree of demand of automakers and OEM's (Original Equipment Manufacturers) in terms of quality and reliability of its products, arising from increasing demand for, comfort, safety and quality of its consumers.

# B. Software testing and test automation

According to Pressman [14] the testing activities consist of a controlled execution of software in order to find an error. Thus, it is considered as a critical element of software quality assurance, representing the final review of the specification, design and code generation.

Thus, many companies have focused their efforts on achieve the completeness of tests in the shortest time possible, leading to automation of the test activities [15]. Dustin [8] sets the test automation as automation, management and execution of test activities, including the development and execution of test scripts and verification of test requirements through automated tools. Thummalapenta [16] adds that test automation is an action in which one seeks to create a mechanically interpretable representation of a manual test case. In addition, Kusarinen [7] points that the researches carried out within the software engineering field have two primary objectives: reduction of production costs and increasing the quality of software products. Once the software testing activities represent a role of great importance to these two questions, the proper implementation of automation in software testing processes can properly enable an interesting combination of these two goals.

An important factor for test automation focusing embedded systems is related to the simulation of the environment in

which the SUT- System Under Test must act, as well as the stimuli provided to the SUT for this simulated environment. The studies [17], [18], [19] and [20] address the subject, proposing ways to implement such simulations, without however perform a proper modeling of these environments. In addition, all these papers aim solutions to a specific business which the embedded systems are present, especially the automotive sector.

# C. Model Driven Architecture- MDA

The MDA is an initiative that has as its main objective, to extract value from models and modeling processes, thus providing a way to deal with the high complexity and interdependencies that exist in software systems. Thus, the MDA standard proposed by OMG propognes that there are several ways to add value to a development process models, such as [21]: using models as a means of intercommunication, automatic derivations of models via automation, simulation and implementation of models and automated extraction of model's information.

The main feature of the MDA focuses on transformations between models. The automation of the transformations of high-level models to executable information systems provides a number of advantages, citing reduces in cost, time, risks of production and maintenance of a system, acting at the same time in the refinement of the system to the specific domain of the problem [21]. However, not all models are suitable for automatic transformations. A model needs to be complete and precise enough to describe the information of the system.

The MOF-Meta Object Facility is a specification proposed by the OMG in order to create a behavioral pattern that can dictate forms of models sharing between various computational tools [22].

The models and relationships between models are one of the main points on the MDA development approach. In this approach, three categories of models are stablished, according to the adopted point of view and the "intention" of the model:

Computation Independent model (CIM): this model represents a vision of the system in which the understanding is independent of computer knowledge. The requirements modeling of a system is usually accomplished by using a computer-independent model, focusing on the role of the system in the environment in which the system will operate [23].

Platform independent model (PIM): the PIM is a platform-independent system implementation. The PIM focuses simultaneously on the description of the operation of the system and hide features related to a particular platform, and thus can be reused across different platforms [23].

Platform specific model (PSM): the PSM is a vision of the system that considers specific details to the development platform. It is created from the platform-independent model (PIM) [11]. A PSM can already be regarded as an implementation of the system and should provide all the information needed for the construction and operation of the system [23].