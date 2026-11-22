Clicking one of the squares to the left of any event in the Code Locations pane brings up a snippet of code that is responsible for that observation. This is demonstrated for problem P4 in Figure 8-14, where events X4, X6, and X7 have been selected. The summary information to the right has been closed to give a better view of the code.

![](bbox=[0.09, 0.2, 0.52, 0.52])

# FIGURE 8-14: Code snippets associated with events of problem P5

Alternatively, you can reveal these same code snippets by double-clicking the problems themselves within the Problems pane, as shown in Figure 8-15, where problem P1 has been selected. In this example, problem X2 occurs when a deallocation was attempted. Also shown is the associated event x1 where the original deallocation was carried out. Obviously, you cannot deallocate a memory address that has already been deallocated. You can call the P1 problem simply by removing the second deallocation.

The P2 problem is a GDI resource leak, caused by hDefPen (see line 23 of Listing 8-5) being repeatedly created but never deleted. As new pens are continually created for each loop iteration, the graphical resources may eventually be used up, causing the program to fail. Problems of this sort are notoriously hard to predict.

In this example, although there is only a single outer loop for testing purposes, and therefore the leak cannot cause a program failure because the closing of the application will automatically release any resources it uses, Inspector XE will still flag it as a potential problem.

Figure 8-16 shows the code snippet associated with the P2 problem, clearly indicating that there is a problem with pen creation. You can solve this by deleting the pen at the end of each loop iteration.