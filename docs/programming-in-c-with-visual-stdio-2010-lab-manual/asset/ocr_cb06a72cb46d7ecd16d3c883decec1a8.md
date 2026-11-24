# Task 9: Update the constructor for the MeasureMassDevice class

+   1. Open the MeasureMassDevice class file.
+   2. At the start of the class, modify the signature of the constructor to take an additional integer value named heartBeatInterval.
+   3. Modify the body of the constructor to store the value of the HeartBeatInterval member in the heartBeatInterval member.
+   4. Below the existing constructor, remove the TODO – Add a chained constructor that calls the previous constructor comment, and add a second constructor that accepts the following parameters:
+      a. A Units instance named deviceUnits.
+      b. A string instance named logFileName.
+   5. Modify the new constructor to implicitly call the existing constructor. Pass a value of 1000 as the heartBeatInterval parameter value.

# Task 10: Handle the HeartBeat event in the UI

+   1. In the task list, locate the TODO – Use a lambda expression to handle the HeartBeat event in the UI task, and then double-click this task. This task is located in the startCollecting_Click method in the code behind the MainWindow window in the Monitor project.
+   2. Remove the comment, and add a lambda expression to handle the deviceHeartBeat event. The lambda expression should take two parameters (name them o and args). In the body of the lambda expression, add code to update the heartBeatTimeStamp label with the text "HeartBeat Timestamp: timestamp" where timestamp is the value of the args.TimeStamp property.

> Hint: Set the Content property of a label to modify the text that the label displays.

# Task 11: Test the solution

+   1. Build the project and correct any errors.
+   2. Start the application.
+   3. Click Start Collecting, and verify that values begin to appear as before. Also note that the HeartBeat Timestamp value now updates once per second.