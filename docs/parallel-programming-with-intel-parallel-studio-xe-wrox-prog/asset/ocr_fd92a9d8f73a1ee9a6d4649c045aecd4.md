![](bbox=[0.21, 0.11, 0.85, 0.49])

FIGURE 3-14: Selecting for locating deadlocks and data races

+   7. Click the Start button. Inspector runs your program, carrying out an analysis as it does so. Inspector targets the analysis to find deadlocks and data races, with the results as shown in Figure 3-15.

The top-left pane of the Inspector window summarizes the problems. The bottom-left pane shows the events associated with any selected problem. Try clicking on the various problems. In Figure 3-15 problem P3, a data race, is selected; its associated events are listed in the lower pane. Altogether, five problems, P2 to P6, are shown as data races. These are marked with an x in a red circle. The other problem, “Cross-thread stack access,” is actually just information, as indicated by its associated yellow triangle, and can be ignored.

+   8. Double-click the P3 problem to reveal the code associated with it (Figure 3-16).

Two code snippets are shown, with the location of one of the events in each. The top code pane, Focus Code Location, shows where the data race was detected during a write event. The lower of the two code snippets, Related Code Location, shows the read event that was involved in the data race.