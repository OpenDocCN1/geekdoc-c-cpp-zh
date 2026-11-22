# # Suppressing by Type Rather Than by Instance

You can also choose to suppress not just a single occurrence of a type of problem, but all occurrences of the type:

+   1. Click the first data race (p1) within the Problems pane.
+   2. Right-click the first observation event (x15) within the Code Locations pane, and select Suppression from the drop-down menu.
+   3. In the Create Private Suppression window, click the line numbers and select * (any) (see Figure 8-10).
+   4. Click the Create button.

![](bbox=[0.08, 0.31, 0.5, 0.55])

**FIGURE 8-10:** Suppressing all data races

A new suppression rule is created suppressing all data races. You should notice that all three data race problems have now been crossed through. Once you have created the suppression rules, the next time you run an analysis all the suppressed problems will be ignored.

# ## Changing the Suppression Mode

You can use the Project Properties window to change how the suppression rules are used (see Figure 8-11). Three options are available from the Suppression mode drop-down menu:

+   - **Do not use suppressions** — Use this if you want to ignore all suppressions.
+   - **Mark problems** — Displays the problems and associated events with each item being written through.
+   - **Delete problems** — This is the default behavior. Any events that match the suppression rules will not be displayed. There will be no hint that they have been suppressed!

> > When a suppression file is being used, and you use Delete problems suppression mode, it is almost impossible to tell from the results of any analysis that some errors have been deleted. It is strongly recommended that as a sanity check, you should always run a final analysis with the suppression mode being either Do not use suppressions or Mark problems.