For instance, when the value of state is changed from 0 to 1, the FSM transitions from the Idle state to the Walk state. Similarly, if the state variable changes, the FSM switches from the present state to a new state. This simple structure demonstrates how an FSM can effectively manage animation states in a clear and logical manner.

![](bbox=[0.25, 0.195, 0.75, 0.395])

Figure 9.1 - A simple character animation control FSM

Each state in an FSM can have specific actions associated with it, either when entering the state or while remaining in it. For example, consider the Idle state: if the player presses and holds the W key, the FSM changes the state value from 0 (Idle) to 1 (Walk) and transitions to the Walk state. During this transition, an action is performed to switch the character's animation from Idle to Walk.

# Implementing an FSM

Based on the concept of an FSM, we can design an FSM class that manages multiple predefined states and handles transitions between them. In this case, we need three states that represent the Idle, Walk, and Attack states. The FSM transitions from one state to another when certain conditions are met.

Let's write code to implement an FSM along with its three states. To begin with, we can define an FSMState class to serve as the base class for individual states and an FSM class to represent the finite-state machine:

```
//FSM.h
class FSMState
{
public:
    virtual void Enter(FSM* FiniteStateMachine) = 0;
    //is called when entering this state
```