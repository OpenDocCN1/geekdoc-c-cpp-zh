change to true, ending the loop when the while statement executes. Figure 9-19 shows a typical execution of the program in which the user enters invalid data twice before “getting it right.” Trying and catching the Exception in a loop ensures that the input data will be the correct type before the program proceeds.

![](bbox=[0.19, 0.21, 0.945, 0.37])

Figure 9-19 Typical execution of HandlingAFormatException program

> In the HandlingAFormatException program, the Convert.ToInt32() method fails when a floating-point value is entered. If you use the Convert.ToDouble() method, it would not throw an Exception if you attempted to convert an integer, because an integer can be automatically promoted to a double.

+   1. In an object-oriented program, you should not place a try...catch block within a loop.
+   2. If a program attempts to use a string with the Convert.ToInt32() method in a try block, it throws a FormatException and execution continues with an appropriate catch block that follows.
+   3. If a program attempts to use a string with the Convert.ToInt32() method without a try block, it throws a FormatException and execution stops.

# THROWING Exceptions BETWEEN METHODS

An advantage of using object-oriented exception-handling techniques is the ability to deal with Exceptions appropriately as you decide how to handle them. When methods from other classes throw Exceptions, they don’t have to catch them; instead, your calling program can catch them, and you can decide what to do. For example, in the HandlingAFormatException