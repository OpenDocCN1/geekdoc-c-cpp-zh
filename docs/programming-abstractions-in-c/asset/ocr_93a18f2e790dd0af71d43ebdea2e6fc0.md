In this diagram, the variable limit has been assigned to address FFF4, and the variable i appears at FFF8. These addresses are in some sense arbitrary in that there is no way to predict exactly which addresses the compiler will assign or whether limit will come before i or the other way around. What you can count on is that both of these variables will be allocated in the region assigned to that stack frame. The gray rectangle at the bottom of the diagram indicates that the computer will need to keep track of additional information about each function call beyond the values of the local variables. If nothing else, each stack frame needs to keep track of the location in the program to which it should return. The format of that information depends on the architecture of the machine and is not at all essential to understanding the data model. The stack diagrams in this book include a gray rectangle in each stack frame both to remind you that this extra information exists and to make it easier to see the extent of each frame visually.

When the program runs, each function has access to its own stack frame and updates the values of the local variables as they change. Assuming that the user has entered 8 as the value of limit, the situation immediately before the first call to raiseToPower looks like this:

![](bbox=[0.3, 0.42, 0.52, 0.49])

Calling raiseToPower(2, 1) creates a new stack frame on top of the existing one. The frame contains entries for the parameter variables n and k, as well as the local variables result and i. The parameter variables are initialized to the values of the arguments, which means that the stack now looks like this:

![](bbox=[0.3, 0.58, 0.52, 0.74])

When raiseToPower returns, its stack frame is discarded, restoring the state before the call.

This example is quite simple and includes none of the complexity involved in creating more accurate memory diagrams. This example does, however, give you