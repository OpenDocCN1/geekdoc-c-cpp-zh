# FIGURE 13.12 The fourth iteration of the class diagram for the elevator problem case study.

![](bbox=[0.056, 0.12, 0.93, 0.68])

Finally, when an Elevator Class object leaves a floor (moving up or down), the appropriate Sensor Class object informs the corresponding Elevator Subcontroller Class object that the elevator has left the floor. The Elevator Subcontroller Class object sends a message to the corresponding Floor Subcontroller Class object informing it that the elevator has left that floor, and the direction in which it is moving. The Floor Subcontroller Class object then sends a message to the corresponding Floor Button Class object to determine if its light is on, and if so, sends a subsequent message to turn itself off.

The various UML diagrams now need to be updated to reflect the fourth iteration of the class diagram of Figure 13.12. The first iteration of the statechart for the Elevator Subcontroller Class is shown in Figure 13.13. The first iteration of the CRC card for