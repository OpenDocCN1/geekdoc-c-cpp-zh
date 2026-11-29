# # COMMON ERRORS AND THEIR MEANING

As you will start your journey through C# coding, you may sometimes find it difficult to interpret the errors produced by Unity in the console. However, after some practice, you will manage to recognize them, to understand (and also avoid) them, and to fix them accordingly. The next list identifies the errors that my students often come across when they start coding in C#.

When an error occurs, Unity usually provides you with enough information to check where it has occurred, so that you can fix it. While many are relatively obvious to spot, some others are trickier to find. In the following, I have listed some of the most common errors that you will come across as you start with C#. The trick is to recognize the error message so that you can understand what Unity is trying to tell you. Again, this is part of the learning process, and you WILL make these mistakes, but as you you see these errors, you will learn to understand them (and avoid them too ::)). Again, Unity is trying to help you by communicating, to the best that it can, where the issue is; by understanding the error messages we can get to fix these bugs easily. So that it is easier to fix errors, Unity usually provides the following information when an error occurs:

+   - Name of the script where the error was found.
+   - The number of the row and column where the error was found.
+   - A description of the error that was found.

So, if Unity was to generate the following message “Assets/Scripts/MyFirstScript.cs (23,34) BCE0085: Unknown identifier: ‘localVariable’”, it is telling us that an error has occurred in the script called MyFirstScript, at the line 23, and around the 34th character (i.e., column) on this line. In this particular message, it is telling us that it can’t recognize the variable localVariable.

So, you may come across the following errors (this list is also available in the resource pack as a pdf file, so that you can print it and keep it close by):

+   - “;” expected: This error could mean that you have forgotten to add a semi-colon at the end of a statement. To fix this error, just go to the line mentioned in the error message and ensure that you add a semi-colon.
+   - Unknown identifier: This error could mean that Unity does not know the variable that you are mentioning. It can be due to at least three reasons: (1) the variable has not been declared yet, (2) the variable has been declared but outside the scope of the method (e.g., declared locally in a different function), or (3) the name of the variable that you are using is incorrect (i.e., spelling or case). Remember, the names of all variables and functions are case-sensitive; so by just using an incorrect case, Unity will assume that you refer to another variable, which, in this case, has not been declared yet.
+   - The best method overload for function ... is not compatible: This error is probably due to the fact that you are trying to call a function and to pass a parameter with a type