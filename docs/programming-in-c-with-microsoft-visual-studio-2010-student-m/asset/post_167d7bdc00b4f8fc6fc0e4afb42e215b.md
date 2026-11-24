
- 9. After the comment TODO: Call the CreateTrapezoid method and build a trapezoid object, add a statement that creates a dynamic variable called trapezoid and initializes it with the value that the CreateTrapezoid method returns. Pass the variables vertexAngleDegrees, lengthSideAB, lengthSideCD, and heightOfTrapezoid as arguments to the CreateTrapezoid method.

You will implement the CreateTrapezoid method in a later step. This method will create an instance of the Ruby Trapezoid class by using the specified data and return it.

- 10. After the comment TODO: Display the lengths of each side, the internal angles, and the area of the trapezoid, add a statement that calls the DisplayStatistics method. Pass the trapezoid object and the trapezoidStatistics text block as parameters to this method.

You will implement the DisplayStatistics method in a later step. This method will call the to_s and area methods of the Ruby Trapezoid class and display the results in the trapezoidStatistics text block on the right of the Ruby Test tab in the WPF window.

- 11. After the comment TODO: Display a graphical representation of the trapezoid, add a statement that calls the RenderTrapezoid method. Pass the trapezoid object and the trapezoidCanvas canvas control as parameters to this method.

The RenderTrapezoid method is already complete. This method queries the properties of the Ruby Trapezoid object and uses them to draw a representation of the trapezoid on the canvas in the lower part of the window.

- 12. In the task list, locate the TODO: Create an instance of the Ruby runtime task, and then double-click this task. This task is located in the CreateTrapezoid method.

- 13. At the start of this method, remove the statement that throws the NotImplementedException exception. After the comment, add a statement that creates a ScriptRuntime object called rubyRuntime. Initialize the rubyRuntime variable with the value that the static CreateRuntime method of the Ruby class returns.

- 14. After the comment TODO: Run the Ruby script that defines the Trapezoid class, add a statement that creates a dynamic object called rubyScript. Initialize the rubyScript variable with the value that the UseFile method of the rubyRuntime object returns. Pass the rubyCode constant as the parameter to the UseFile method.

This statement causes the Ruby runtime to load the Trapezoid.rb script. The rubyScript object contains a reference to this script that you can use to invoke functions and access classes that are defined in this script.

- 15. After the comment TODO: Call the CreateTrapezoid method in the Ruby script to create a trapezoid object, add a statement that creates a dynamic object called rubyTrapezoid. Initialize the rubyTrapezoid variable with the value that the CreateTrapezoid method of the rubyScript object returns. Pass the vertexAngleDegrees, lengthSideAB, lengthSideCD, and heightOfTrapezoid variables as parameters to the CreateTrapezoid method.

This statement invokes the CreateTrapezoid function in the Ruby script. The DLR marshals the arguments that are specified and passes them as parameters to the CreateTrapezoid function. This function creates an instance of the Trapezoid class and returns it. The rubyTrapezoid object then holds a reference to this object.

Note: The rubyScript variable is a dynamic object, so IntelliSense does not display the CreateTrapezoid method.

- 16. After the comment TODO: Return the trapezoid object, add a statement that returns the value in the rubyTrapezoid variable.

- 17. In the task list, locate the TODO: Use a StringBuilder object to construct a string holding the details of the trapezoid task, and then double-click this task. This task is located in the DisplayStatistics method.

- 18. After the comment, add a statement that creates a new StringBuilder object called builder.

- 19. After the comment TODO: Call the to_s method of the trapezoid object to return the details of the trapezoid as a string, add a statement that calls the ToString method of the trapezoid variable and appends the result to the end of the builder object.

The DLR automatically converts the ToString method call into a call to the to_s method in the Ruby object. The to_s method constructs a Ruby string, which is unmarshaled into a .NET Framework string.

- 20. After the comment TODO: Calculate the area of the trapezoid object by using the area method of the trapezoid class, add code that calls the area method of the trapezoid variable, converts the result into a string, and appends this string to the end of the builder object.

- 21. After the comment TODO: Display the details of the trapezoid in the TextBlock control, add a statement that sets the Text property of the trapezoidStatistics control to the string that is constructed by the builder object.

- 22. Build the application and correct any errors.

## Task 6: Test the Ruby code

- 1. Run the application.

- 2. In the Dynamic Language Interop Tests window, click the Ruby Test tab.

- 3. Set the Vertex A slider to 75, set the Length of Base slider to 200, set the Length of Top slider to 100, set the Height slider to 150, and then click Visualize.

Verify that a representation of the trapezoid is displayed in the canvas in the lower half of the window and the statistics for the trapezoid appear in the text block that is to the right. The area of the trapezoid should be 22,500.

- 4. Experiment with different values for the slider controls, and then click Visualize. If you specify values that are outside the range for the set of trapezoids that the Trapezoid class can model, a message box should be displayed to indicate the problem. This error message is raised by the constructor in the Trapezoid class. The DLR catches the error and converts it into a .NET Framework Exception object. The visualize_Click method caches this exception and displays the error in a message box.

- 5. Close the Dynamic Language Interop Tests window, and then return to Visual Studio.

## Exercise 2: Using a COM Component from a Visual C# Application

### Scenario

One of the WPF applications that analyzes data that is retrieved from measuring devices needs to use this data to plot a range of graphs. Rather than write your own routines to plot and draw graphs, you will use the wide range of graphing capabilities already available through Office Excel.

You will use COM interop from a Visual C# application to invoke Office Excel and generate a graph with data that the Visual C# application provides.

The main tasks for this exercise are as follows:

- 1. Examine the data files.
- 2. Open the starter project and examine the StressData type.
- 3. Examine the GraphWindow test harness.
- 4. Copy data to an Office Excel worksheet.
- 5. Generate an Office Excel graph.
- 6. Complete the test harness.
- 7. Test the application.

## Task 1: Examine the data files

- 1. Using Windows Explorer, move to the E:\Labfiles\Lab 15 folder, and then verify that this folder contains the following three text files:
    - 298K.txt
    - 318K.txt
    - 338K.txt
- 2. Using Notepad, open the 298K.txt file.
  This file contains results from the deflection tests for steel girders that were subjected to various pressures at a temperature of 298 Kelvin. The number on a line by itself at the top of the file is the temperature at which the tests were performed (298). The remaining lines contain pairs of numbers; the numbers in each pair are separated by a comma. These numbers are the pressure applied, which is measured in kiloNewtons (kN), and the deflection of the girder, which is measured in millimeters.
- 3. Close Notepad.
- 4. Using Notepad, open the 318K.txt file.
  This file is in the same format as the 298K.txt file. It contains the results of deflection tests that were performed at a temperature of 318 Kelvin. Notice that the final few lines do not contain any deflection data because the test was halted at a force of 1,000 kN.
- 5. Close Notepad.
- 6. Using Notepad, open the 338K.txt file.
