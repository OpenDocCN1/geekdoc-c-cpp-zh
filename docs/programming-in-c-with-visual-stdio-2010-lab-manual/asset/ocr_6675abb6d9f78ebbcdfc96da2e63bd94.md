| Assembly | Path |
|---|---|
| IronRuby | C:\Program Files\IronRuby 1.0v4\bin\IronRuby.dll |
| IronRuby.Libraries | C:\Program Files\IronRuby 1.0v4\bin\IronRuby.Libraries.dll |

+   3. Review the task list.

+   4. In the task list, locate the TODO: Add Namespaces containing IronPython and IronRuby runtime support and interop types task, and then double-click this task.

+   5. Add a using statement to bring the IronRuby namespace into scope.

+   6. In the InteropTestWindow class, examine the rubyCode string constant near the start of the class.

The rubyCode constant specifies the name and location of the Ruby script that contains the Trapezoid class.

+   7. In the task list, locate the TODO: Retrieve the values specified by the user. These values are used to create the trapezoid task, and then double-click this task. This task is located in the visualize_Click method. This method is called when the user clicks the Visualize button, after the user has specified the data for the trapezoid.

+   8. After the TODO comment, add code that performs the following tasks:

+   a. Create an integer variable called vertexAlnDegrees. Initialize this variable with the value of the vertexA slider control.

Hint: Use the Value property of a slider control to read the value. This value is returned as a Double value, so use a cast to convert it to an integer. This cast is safe because the slider controls are configured to return integer values in a small range, so no data will be lost.

+   b. Create an integer variable called lengthSideAB. Initialize this variable with the value of the sideAB slider control.

+   c. Create an integer variable called lengthSideCD. Initialize this variable with the value of the sideCD slider control.

+   d. Create an integer variable called heightOfTrapezoid. Initialize this variable with the value of the height slider control.