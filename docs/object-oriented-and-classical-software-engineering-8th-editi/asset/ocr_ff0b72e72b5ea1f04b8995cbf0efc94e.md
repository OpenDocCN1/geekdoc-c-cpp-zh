# FIGURE 13.11 The second iteration of a normal scenario for the elevator problem case study.

+   1. User A presses the Up floor button at floor 3 to request an elevator. User A wishes to go to floor 7.
+   2. The floor button informs the elevator controller that the floor button has been pushed.
+   3. The elevator controller sends a message to the Up floor button to turn itself on.
+   4. The elevator controller sends a series of messages to the elevator to move itself up to floor 3. The elevator contains User B, who has entered the elevator at floor 1 and pressed the elevator button for floor 9.
+   5. The elevator controller sends a message to the elevator doors to open themselves.
+   6. The elevator controller starts the timer.
+   7. User A enters the elevator.
+   8. User A presses elevator button for floor 7.
+   9. The elevator button informs the elevator controller that the elevator button has been pushed.
+   10. The elevator controller sends a message to the elevator button for floor 7 to turn itself on.
+   11. The elevator controller sends a message to the elevator doors to close themselves after a timeout.
+   12. The elevator controller sends a message to the Up floor button to turn itself off.
+   13. The elevator controller sends a series of messages to the elevator to move itself up to floor 7.
+   14. The elevator controller sends a message to the elevator button for floor 7 to turn itself off.
+   15. The elevator controller sends a message to the elevator doors to open themselves to allow User A to exit from the elevator.
+   16. The elevator controller starts the timer.
+   17. User A exits from the elevator.
+   The elevator controller sends a message to the elevator doors to close themselves after a timeout.
+   The elevator controller sends a series of messages to the elevator to move itself up to floor 9 with User B.

Elevator Class object is nearing that floor. The Scheduler Class object now checks whether there is a request to stop at that floor. If not, it sends a message to the Elevator Subcontroller Class object, which then sends a message to the appropriate Elevator Class object to move itself one further floor in the same direction. But if there is a request to stop, the Scheduler Class object informs the Elevator Subcontroller Class object accordingly, and then updates its request list appropriately. The Elevator Subcontroller Class object then sends a message to the relevant Elevator Button Class object to ask whether its light is off. If not, it sends a subsequent message to that Elevator Button Class object to turn itself off.

When an Elevator Class object stops at a floor, the corresponding Elevator Subcontroller Class object sends a message to the appropriate Elevator Doors Class object to open itself; it then starts its timer. After a time-out, it sends the appropriate message to that Elevator Doors Class object to close itself.