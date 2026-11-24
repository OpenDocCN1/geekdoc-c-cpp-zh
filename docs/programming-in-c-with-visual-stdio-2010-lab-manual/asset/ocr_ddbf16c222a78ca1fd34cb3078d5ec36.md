parameter is the item that the CreateQuery method returns. Iterating through this list runs the LINQ query.

+   2. Delete the TODO - Execute the LINQ query comment, and then add code to the FormatResults method to perform the following task:

+   • For each item that the query returns, format and append the details of each item to the builder StringBuilder object. Each item should be formatted to display the following properties in a double-tab delimited format:

+   i. TestDate

+   ii. Temperature

+   iii. AppliedStress

+   iv. Deflection

+   3. Build the solution and correct any errors.

# Task 7: Run the query by using a BackgroundWorker object

+   1. In the task list, locate the TODO - Add a BackgroundWorker DoWork event handler to invoke the query operation task, and then double-click this task. This task is located in the DisplayResults_Click method. This method calls the CreateQuery method to generate the LINQ query that matches the criteria that the user specifies, and it then runs the query to generate and format the results by using a BackgroundWorker object called workerThread.

+   2. Delete the TODO - Add a BackgroundWorker DoWork event handler to invoke the query operation comment, and then define an event handler for the workerThread.DoWork event. Add code the event handler to invoke the FormatResults method, passing the query object as the parameter to the method. Store the value that the method returns in the Result parameter of the DoWork event handler.

+   3. Build the solution and correct any errors.

# Task 8: Display the results

+   1. Below the event handler for the DoWork event, add an event handler for the workerThread.RunWorkerComplete event. Add code to the event handler to perform the following tasks: