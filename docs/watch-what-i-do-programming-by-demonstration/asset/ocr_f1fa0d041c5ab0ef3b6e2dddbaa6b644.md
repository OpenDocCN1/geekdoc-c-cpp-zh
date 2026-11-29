moved, and the thickness of the arch elements is made proportional to what it was in the original.

![](bbox=[0.35, 0.17, 0.87, 0.43])

Figure 11. Before and after applying the Arch operation

# Storyboards: A Pictorial Representation Of Program Code

A problem in many previous programming by demonstration systems has been how to give the user feedback about what the system has learned as a result of recording operations. The programming by demonstration system generates code in a programming language, but the user of the graphical interface does not want to see this code as the definition of the new command. The code is confusing because the user did not write that code him or herself.

We borrow the idea of a storyboard from animation and multimedia design. Storyboards are graphs of snapshots of the state of a moving image, with time along the horizontal axis. Storyboards may be one-dimensional, or one-and-a-half dimensional, with the half dimension being discrete “tracks”. Events appearing vertically aligned in different tracks are synchronized in time. Storyboards are effective because they provide a static view of a dynamic process, and help the user visualize how events unfold over time.

The execution of a program is, like an animation, a sequence of events that unfold over time. If the events are interactions with a graphical interface, this suggests that a storyboard can be an effective means of visualizing program states. What’s really important about program text in a conventional programming language is that it provides a static description of the dynamic process of executing