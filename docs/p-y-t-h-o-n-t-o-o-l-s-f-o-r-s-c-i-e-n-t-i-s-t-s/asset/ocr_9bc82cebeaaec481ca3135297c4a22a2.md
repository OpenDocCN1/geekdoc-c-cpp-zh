![](bbox=[0.24, 0.06, 0.88, 0.2])

Figure 4-28: The Profiler pane

The Total Time column shows the time taken by the specified item and every function called by it (indented underneath it). The Local Time column counts only the time spent in a particular callable object's own scope. Based on the Local Time, the list object took 14.8 microseconds to run versus only 400 nanoseconds for the set. Because the two functions were identical except for their inputs, we can surmise that a hashable set is a better data type than a list for doing membership searches.

Note that you can select files by using the text box at the top of the Profiler pane and run them with the green “play” arrow at the right of the box (Figure 4-28). Other options include showing the program’s output, saving the profiling data, loading profiling data for comparison, and clearing comparisons.

To learn more about the Profiler, including the option to measure the memory usage of your code, see https://docs.spyder-ide.org/5/panes/profiler.html.

# The Debugger Pane

Debugging is the process of detecting and removing errors (“bugs”) in code that can cause it to crash, return incorrect results, or otherwise behave unexpectedly. Python automatically produces error messages that can help you determine what part of your code is failing.

For a more sophisticated approach, Spyder integrates the enhanced ipdb debugger that’s part of the Python standard library. With the debugger tool, you can walk through your code line by line checking for problems.

Going into the details of the debugger is beyond the scope of this book, and you’ll probably write a lot of code without needing it. If you’re curious, however, you can get a good overview at https://docs.spyder-ide.org/5/panes/debugging.html, and there are many online tutorials and videos for the debugger that use real-life coding examples.