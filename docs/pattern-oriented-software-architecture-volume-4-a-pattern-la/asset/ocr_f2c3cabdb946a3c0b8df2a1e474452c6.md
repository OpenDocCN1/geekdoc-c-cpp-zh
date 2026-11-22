# Model-View-Controller **

When transforming a Domain MODEL (182) into a technical software architecture, or specifying an agent in a PRESENTATION-ABSTRACTION-CONTROL (191) configuration ... we must consider that the user interface of an application changes more frequently than its domain functionality.

User interfaces are prone to change requests: some must support multiple look-and-feel skins, others must address specific customer preferences. However, changes to a user interface must not affect an application's core functionality, which is generally independent of its presentation, and also changes less frequently.

Changes to a user interface should be both easy and local to the modified interface part. A changeable user interface must however not degrade the application's quality of service: at any time it must display the current state of computation, and respond to state changes immediately. To further complicate matters, in a system that supports multiple look-and-feel skins, each skin can change at a different rate, which requires additional decoupling of different user interface parts.

Therefore:

Divide the interactive application into three decoupled parts: processing, input, and output. Ensure the consistency of the three parts with the help of a change propagation mechanism.

![](bbox=[0.1, 0.67, 0.86, 0.88])