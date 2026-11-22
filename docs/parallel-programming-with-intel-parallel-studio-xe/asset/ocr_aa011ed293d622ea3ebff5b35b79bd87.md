+   - Select the Suppress option from the drop-down menu.
+   - In the Create Private Suppression window, click in the line number column of the first entry. This enables you to access a drop-down menu, where you should select * (any).
+   - Repeat this for the remaining lines.
+   - Click the Create button.

All data race problems are now shown as crossed through. Notice that the Read observation of P1 problem that is not crossed through. This is because when you created the suppression rule, the lines all had the Write description.

+   10. If you like, you can re-create the suppression rule and change the Write entries to * (any), as in step 9. Now all observations will be suppressed.

# # FIXING DATA RACES

After detecting deadlocks or data races in your program, you need to fix them. Cilk Plus, OpenMP, and TBB each have their own constructs that will help. Don't forget that you can borrow constructs from one parallel model and use them in another (see the section "Choosing the Right Parallel Constructs" in Chapter 1).

You can use the following strategies to deal with data races:

+   - Use local variables rather than shared variables.
+   - Restructure your code or change your algorithm.
+   - Use objects that are designed to be safely shared across threads.
+   - Use atomic operations.
+   - Use locks or other synchronization constructs to enforce mutual exclusion.

Before deciding to use a construct, you should see if you can fix your data race problem by using local variables or restructuring your code.

# # Using Cilk Plus

You can use three different kinds of Cilk Plus objects to handle shared data:

+   - Reducers
+   - Holders
+   - Home-grown reducers

Home-grown reducers are not covered in the book. You can find more information about them in the online help that is distributed with the Intel compiler.

Cilk Plus does not have any locks available, but you can use synchronization objects from TBB or system locks provided by the OS.