![](bbox=[0.153, 0.113, 0.752, 0.477])

FIGURE 8-11: Changing how suppression filters are used

Suppressing known problems can aid with development. If you are already aware of certain problems, you can suppress them, which enables you to focus on and fix those problems of which you were not aware. At the end of this chapter is a discussion on different ways of fixing data races in Cilk Plus, OpenMP, and TBB.

The next section of this chapter shows how to detect memory errors. Before you read that, however, you can use Activity 8-3 to experiment with suppression files.

# ACTIVITY 8-3: USING THE SUPPRESSION FILTERS

# Creating a Suppression Rule

+   1. Repeat Activity 8-1.
+   2. Suppress the data race problem p1:
+      - Right-click one of its observations in the Code Locations pane.
+      - Select the Suppression option from the drop-down menu.
+      - In the Create Private Suppression window, click the Create button.

The first data race problem (p1) and its observations should now be crossed through.