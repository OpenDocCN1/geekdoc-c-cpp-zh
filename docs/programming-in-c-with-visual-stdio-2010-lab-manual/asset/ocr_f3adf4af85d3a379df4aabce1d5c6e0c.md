+   9. After the comment TODO: Call the CreateTrapezoid method and build a trapezoid object, add a statement that creates a dynamic variable called trapezoid and initializes it with the value that the CreateTrapezoid method returns. Pass the variables vertexALnDegrees, lengthSideAB, lengthSideCD, and heightOfTrapezoid as arguments to the CreateTrapezoid method.
+   
+   You will implement the CreateTrapezoid method in a later step. This method will create an instance of the Ruby Trapezoid class by using the specified data and return it.

+   10. After the comment TODO: Display the lengths of each side, the internal angles, and the area of the trapezoid, add a statement that calls the DisplayStatistics method. Pass the trapezoid object and the trapezoidStatistics text block as parameters to this method.
+   
+   You will implement the DisplayStatistics method in a later step. This method will call the to_s and area methods of the Ruby Trapezoid class and display the results in the trapezoidStatistics text block on the right of the Ruby Test tab in the WPF window.

+   11. After the comment TODO: Display a graphical representation of the trapezoid, add a statement that calls the RenderTrapezoid method. Pass the trapezoid object and the trapezoidCanvas canvas control as parameters to this method.
+   
+   The RenderTrapezoid method is already complete. This method queries the properties of the Ruby Trapezoid object and uses them to draw a representation of the trapezoid on the canvas in the lower part of the window.

+   12. In the task list, locate the TODO: Create an instance of the Ruby runtime task, and then double-click this task. This task is located in the CreateTrapezoid method.

+   13. At the start of this method, remove the statement that throws the NotImplementedException exception. After the comment, add a statement that creates a ScriptRuntime object called rubyRuntime. Initialize the rubyRuntime variable with the value that the static CreateRuntime method of the Ruby class returns.

+   14. After the comment TODO: Run the Ruby script that defines the Trapezoid class, add a statement that creates a dynamic object called rubyScript. Initialize the rubyScript variable with the value that the UseFile method of the rubyRuntime object returns. Pass the rubyCode constant as the parameter to the UseFile method.