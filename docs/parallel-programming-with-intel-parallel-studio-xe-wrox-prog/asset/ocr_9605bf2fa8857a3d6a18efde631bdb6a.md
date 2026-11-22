*continued*

+   3. Run a new analysis:
+   > Select File > New > Analysis.
+   > Highlight the Detect Deadlocks and Data Races analysis.
+   > Click the Start button.

You should notice that all the previous errors are no longer displayed.

# Deleting a Suppression Rule

+   4. Start a new analysis, but before clicking Start button, modify the suppression mode in the Project Properties window:
+   > Select File > New > Analysis.
+   > Highlight the Detect Deadlocks and Data Races analysis.
+   > Click the Project Properties button.
+   > In the Advanced section of the Project Properties dialog, set the suppression mode to Mark problems, and then click OK.
+   > Click the Start button.

+   5. In the new analysis:
+   > Right-click one of its observations within the Code Locations pane.
+   > Select the Do Not Suppress option from the drop-down menu.
+   > In the Delete Private Suppressions window, check the box for the name of the file (in the top half of the window).
+   > Click the Remove button.

The first data race problem (p1) and its observations are no longer crossed through.

+   6. Run a new analysis.
+   You should see that the p1 problem is now displayed.

# Suppressing by Type

+   7. Delete all the suppression rules (as in steps 4 to 6).

+   8. Run a new analysis, but before you click Start, make sure that Delete problems is selected in the Project Properties window.

+   9. Suppress all data races:
+   > Select the p1 data race problem.
+   > Right-click one of its observations within the Code Locations pane.