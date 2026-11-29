Controller has a fault such that, when the door is moving down, the user stops it with a control device signal. Next, suppose the user provides another control signal, and the door starts moving down again, but now the laser beam safety device no longer works, and the door continues closing until it reaches the end of the down track. When writing tests for the Garage Door Controller manually we could make a following test:

+   1. Close door
+   2. Laser beam crossed
+   3. End of up track
+   4. Close door
+   5. Door closing interrupt
+   6. Continue closing
+   7. End of down track
+   8. And the rest of transitions related to opening the door

The fault would remain uncaught. As the test generator selects the transition path randomly, then generating all transitions might generate a test that first goes through “door closing interrupt,” “continue closing,” and then “laser beam crossed.” The likelihood of discovering the fault can be increased significantly by generating test for “all transition pairs” or even “transition triplets.” All pairs would mean that the generated test will have such sequences of transitions (Figures 17.10 through 17.13):

![](bbox=[0.12, 0.56, 0.88, 0.88])

Figure 17.10 Test cases for the all transitions test objective.