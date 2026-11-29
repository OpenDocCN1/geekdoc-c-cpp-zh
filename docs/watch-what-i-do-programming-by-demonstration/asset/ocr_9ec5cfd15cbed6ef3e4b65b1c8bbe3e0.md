To get started, I define an icon for the function:

![](bbox=[0.2, 0.165, 0.49, 0.255])

I create two sub-icons to hold the argument and value, and then draw some (crude) graphics to indicate the icon's purpose:

![](bbox=[0.2, 0.315, 0.49, 0.41])

Finally I make the outside border invisible:

![](bbox=[0.22, 0.455, 0.46, 0.51])

I now select the icon, invoke the “define” operation, and type in the name “factorial.” This associates a name with the icon. The first thing the system does with a newly created function is to capture the screen state. Whenever the function is invoked, it restores the screen to this state. This is so that the function will execute the same way regardless of what is on the screen when it is called. So before invoking “define,” I make sure that I clear off any extraneous icons lying around. Icons may be deliberately left on the screen when function is defined; these act as global variables. When the function is invoked, the “global” icons and their current values are restored to the screen (if they weren’t already present) and are therefore available to the function.

As soon as I invoke the “define” operation, the system enters “remember mode,” causing every action I subsequently do to be recorded in a script attached to the icon. So one defines functions simply by working out examples on the screen. Programs are created as a side effect. Here I’ll arbitrarily work out the value of factorial for the number “6”. (Choosing good examples is an art. One wants both typical values and boundary cases. Even in conventional programming, choosing