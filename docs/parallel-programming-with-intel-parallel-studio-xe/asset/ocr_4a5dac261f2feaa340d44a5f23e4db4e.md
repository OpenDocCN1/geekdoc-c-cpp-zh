![](bbox=[0.146, 0.112, 0.574, 0.243])

FIGURE 11-7: A list of data sharing events

# Using Filters

Filtering events is a very important step of the data sharing analysis. Filters enable you to find the source of the current issue and reduce the performance penalty caused by the analysis itself.

Filtering operates in two different modes:

+   - Suppression
+     - Suppression filters discard events.
+     - Suppression filters work by exclusion.
+   - Focus
+     - Focus filters home in on code or data ranges that you specify.
+     - Focus filters work by inclusion.

It's quite normal to use both kinds of filters in the same analysis session, swapping between filter sets as you narrow down a problem. The following examples use two different approaches to using the filters. In the first example, when an error is detected, you apply a suppression filter and then search for the next data race. The second example assumes that you have a good idea which part of the code is causing a problem. You then set up focus filters to home in on this area.

# Using Suppression Filters to Discard Unwanted Events

The build_with_openmp program has several data races that have already been identified. Clicking the data sharing analysis button and starting a debug session results in the debugger stopping at the first data race event. The debugger displays the region of the code where the data race is located.

> > There is no guarantee in which order the data races occur, so the events presented here may appear in a different location for every run.

The debugger stops at the source location where a data sharing issue occurs (see Figure 11-8). The serial variable seems to be the source of the problem.

Three threads are captured, as shown in Figure 11-9. Three threads are accessing the same serial variable. Two of them are trying to read from and write into the serial variable, and one is reading from it. Two threads are incrementing the serial variable at line 101, and one thread is reading serial at line 102 (primary.serial = serial).