# Code Definition

In previous versions of Visual Studio, it was very tedious to look up a class definition or its implementation. To navigate this task, you had to use Go To Definition, but this function took your eye from the current code position to a new code file. In Visual Studio 2010, a new Code Definition Window automatically navigates to the given type as you move the caret around in your code.

Figure 2-14 shows that, as soon as you move to the form1 text, the Code Definition window opens the Form1.cs file and navigates to the class definition of the form1 class.

![](bbox=[0.09, 0.27, 0.75, 0.58])

FIGURE 2-14: Code Definition window in action

# Debugging

The last feature to note regarding the code editor window is related to debugging. In Visual Studio 2010, you can utilize much better management options for breakpoints. One of the most powerful functions is the capability to label breakpoints.

For example, let's say that you have a NameLabels label assigned to all parts of the code that have something to do with the Name property. In the Breakpoints tool window, you can filter on labels, which is very helpful if you have organized labels within the solution, and, say, you must debug based on a dedicated, assigned label.

# Generate From Usage

The Generate From Usage feature was designed to help Test Driven Development (TDD). When following the principles of TDD, developers write the unit and other tests for the project based on the specification, before the actual code that will be tested is written. When the developers are finished with the tests, the classes and functions are implemented, and, as the process advances,