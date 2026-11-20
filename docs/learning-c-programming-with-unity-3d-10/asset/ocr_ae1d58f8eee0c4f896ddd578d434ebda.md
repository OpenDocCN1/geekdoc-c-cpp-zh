![](bbox=[0.3, 0.09, 0.7, 0.35])

In the above screenshot, we swapped the First component with the Second. Even after changing the order in which they appear in the components list, we get no change in the Console's log output. This tells us that there's no specific order in which the objects are created and how they are ordered in the gameObject's components list. However, there is a simple system in which we can change the execution order manually.

In Unity 3D under the Edit → Preferences → Script Execution Order, we can open a panel that tells Unity 3D how to prioritize when a class is called. By clicking on the + icon on the lower right of the panel, we can add our classes to an ordered list.

![](bbox=[0.28, 0.53, 0.72, 0.8])

After your classes have been added to the list, you can make any changes by altering the number in the box to the right. Clicking on the – icon removes them from the list. Press Apply once you've added all of your classes to the list.