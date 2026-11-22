
![](img/9419ba816871e73387125a555808e12e_435_0.png)

FIGURE 13.7 The first iteration of the statechart for the Elevator Controller Class.

state Processing New Request of Figure 13.7, and the button is turned on. The following state is Elevator Event Loop.

Next, the elevator nears floor 3. First consider the STD approach. In Figure 12.17, the elevator goes into state S (U, 3); that is, it stops at floor 3, about to go up. (Because the simplifying assumption has been made of only one elevator, the argument e in Figure 12.17 is suppressed here.) Now the doors close (Figure 12.17), the Up floor button is turned off (Figure 12.16), and the elevator starts to move toward floor 4.

Returning to the statechart of Figure 13.7, consider what happens when the elevator nears floor 3. Because the elevator is in motion, the next state entered is Determining If Stop Requested. The requests are checked and, because User A has requested the elevator to stop there, the next state is **Stopping At Floor**. The elevator stops at floor 3, the doors open, and the timer starts. The elevator button for floor 3 has not been pressed, so state **Elevator Event Loop** is next. User A enters and presses the elevator button for floor 7. Therefore, the next state is again **Processing New Request**, followed again by **Elevator Event Loop**. The elevator has stopped and two requests are pending, so state **Closing Elevator Doors** is next and the doors close after a timeout. The floor button at floor 3 was pressed by User A, so **Turning Off Floor Button** is the following state, and the floor button is turned off. State **Processing Next Request** is next, and the elevator starts to move toward floor 4. The relevant aspects of the corresponding diagram clearly are equivalent with respect to this scenario; you may wish to consider other possible scenarios as well.

From the preceding discussion, it should come as no surprise to learn that Figure 13.7 was constructed from the scenarios. More precisely, the specific events of the scenarios were generalized. For example, consider the first event of the scenario of Figure 13.3, User A presses the Up floor button at floor 3. This specific event is generalized to an arbitrary button (floor button or elevator button) being pushed. Then, there are two possibilities. Either the button already is turned on (in which case nothing happens) or the button is turned off (in which case action must be taken to process the user's request).

To model this event, the **Elevator Event Loop** state is drawn in Figure 13.7. The case of an already turned on button is modeled by the do-nothing loop with event button pushed, button turned on in the top left-hand corner of Figure 13.7. The other case, a turned-off button, is modeled by the arrow labeled with the event button pushed, button turned off leading to state **Processing New Request**. From event 2 of the scenario it is clear that the operation Turn on button is needed in this state. Furthermore, the purpose of the user's action of pressing an arbitrary button is to request an elevator (floor button) or request an elevator to move to a specific floor (elevator button), so operation Update requests also must be carried out in the state **Processing New Request**.

Now consider event 3 of the scenario. An elevator arrives at floor 3. This was generalized to the concept of an arbitrary elevator moving between floors. The motion of the elevator is modeled by the event elevator moving in direction d, floor f is next and the state **Determining If Stop Requested**. But there again are two possibilities, either a request to stop at floor f or no such request. In the former case, corresponding to event no request to stop at floor f, the elevator simply must be in the state of **Continuing Moving** one more floor in direction d. In the latter case (corresponding to event user has requested stop at floor f), from the scenario of Figure 13.3 it is clear that it is necessary to Stop elevator (from event 3), and then Open doors and start timer (from events 4 and 5), state **Stopping At Floor** is needed to perform these actions. Also, similar to the **Processing New Request** request, it becomes apparent that it is necessary also to Update requests in state **Stopping At Floor**. In addition, generalizing event 9 of the scenario leads to the realization that the floor button has to be turned off if it is turned on. This is modeled by state **Turning Off Floor Button**, together with the two events above the box representing that state. Similarly, generalizing event 11 of the scenario implies that the elevator button has to be turned off if it is turned on. This is modeled by state **Turning Off Elevator Button**, together with the two events above the box representing that state. Generalizing event 8 of the scenario of Figure 13.3 yields state **Closing Elevator Doors**: generalizing event 10 yields state **Processing Next Request**. However, the need for the state **Going Into Wait State** and the event no requests pending, doors closed is deduced by generalizing an event of a different scenario, one in which the user exits from the elevator but no buttons remain turned on.

## 13.7 The Test Workflow: Object-Oriented Analysis

At this point, the functional, entity class, and dynamic models appear to be complete and the test workflow resumes. The next step is to review the analysis workflow to date. One component of this review, as suggested in Section 13.5.2, is to use CRC cards. Accordingly, CRC cards are filled in for each of the entity classes, Button Class, Elevator Button Class, Floor Button Class, Elevator Class, and Elevator Controller Class. The CRC card for Elevator Controller Class, shown in Figure 13.8, is deduced from the class diagram of Figure 13.5 and the statechart of Figure 13.6. In more detail, the RESPONSIBILITY of Elevator Controller Class is obtained by listing all the operations in the statechart for Elevator Controller Class (Figure 13.7). The COLLABORATION of the Elevator Controller Class is determined by examining the class diagram of Figure 13.6 and noting that classes Elevator Button Class, Floor Button Class, and Elevator Class interact with class Elevator Controller Class.

FIGURE 13.8 The first iteration of the CRC card for the Elevator Controller Class.

| CLASS | Elevator Controller Class |
| :--- | :--- |
| RESPONSIBILITY | |
| 1. Turn on elevator button | |
| 2. Turn off elevator button | |
| 3. Turn on floor button | |
| 4. Turn off floor button | |
| 5. Move elevator up one floor | |
| 6. Move elevator down one floor | |
| 7. Open elevator doors and start timer | |
| 8. Close elevator doors after timeout | |
| 9. Check requests | |
| 10. Update requests | |
| COLLABORATION | |
| 1. Elevator Button Class | |
| 2. Floor Button Class | |
| 3. Elevator Class | |

This CRC card highlights two major problems with the first iteration of the object-oriented analysis.

- 1. Consider responsibility 1. Turn on elevator button. This command is totally out of place in the object-oriented paradigm. From the viewpoint of responsibility-driven design (Section 1.9), objects (instances) of Elevator Button Class are responsible for turning themselves on or off. Also, from the viewpoint of information hiding (Section 7.6), the Elevator Controller Class should not have the knowledge of the internals of Elevator Button Class need to turn on a button. The correct responsibility is this: Send a message to Elevator Button Class to turn itself on. Similar changes are needed for responsibilities 2 through 6 in Figure 13.8. These six corrections are reflected in Figure 13.9, the second iteration of the CRC card for the Elevator Controller Class.

- 2. A class has been overlooked. Returning to Figure 13.8, consider responsibility 7. Open elevator doors and start timer. The key concept here is the notion of state. The attributes of a class are sometimes termed state variables. The reason for this terminology is that, in most object-oriented implementations, the state of the product is determined by the values of the attributes of the various component objects. The statechart has many features in common with a finite state machine. Accordingly, it is not surprising that the concept of state plays an important role in the object-oriented paradigm. This concept can be used to help determine whether a component should be modeled as a class. If the component in question possesses a state that is changed during execution of the implementation, then it probably should be modeled as a class. Clearly, the doors of the elevator possess a state (open or closed), and Elevator Doors Class therefore should be a class.

FIGURE 13.9 The second iteration of the CRC card for the Elevator Controller Class.

| CLASS | Elevator Controller Class |
| :--- | :--- |
| RESPONSIBILITY | |
| 1. Send message to Elevator Button Class to turn on button | |
| 2. Send message to Elevator Button Class to turn off button | |
| 3. Send message to Floor Button Class to turn on button | |
| 4. Send message to Floor Button Class to turn off button | |
| 5. Send message to Elevator Class to move up one floor | |
| 6. Send message to Elevator Class to move down one floor | |
| 7. Send message to Elevator Doors Class to open | |
| 8. Start timer | |
| 9. Send message to Elevator Doors Class to close after timeout | |
| 10. Check requests | |
| 11. Update requests | |
| COLLABORATION | |
| 1. Elevator Button Class (subclass) | |
| 2. Floor Button Class (subclass) | |
| 3. Elevator Doors Class | |
| 4. Elevator Class | |
