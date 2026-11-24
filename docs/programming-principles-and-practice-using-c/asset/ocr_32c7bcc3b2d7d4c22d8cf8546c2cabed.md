This is also an example of the “design for testing” that we have alluded to: some programs are far easier to test than others, and if we think about testing from the very onset of our design, we can build systems that are better organized and easier to test (§26.2). Better organized? Consider:

![](bbox=[0.42, 0.2, 0.59, 0.39])

This diagram is obviously simpler than the diagrams above. We can start building this system with less forethought – just use our favorite GUI library wherever in the code we need to communicate with the user. It will probably also require less code than our hypothetical application with both text and graphical I/O. How then can our application using an explicit interface and more parts be better organized than a “simple and straightforward” application where the GUI logic is dispersed throughout the code?

Well, to have two interfaces, we need to carefully define the interface between the “main program” and I/O. In fact, we need to define a common I/O interface layer (similar to the “translator” we used to test the GUI in isolation from the “main program”):

![](bbox=[0.28, 0.64, 0.7, 0.86])