ing our project to the database we selected. The advantage of using this kind of strategy is to avoid unnecessary system debug processes and simplify this debug procedure.

+   D. A sequence of OleDbExceptionError messages will be displayed if an error related to the OleDb connection occurred.
+   E. An InvalidOperationExceptionError message will also be displayed if an invalid operation error were encountered.
+   F. This step is used to confirm that our database connection is successful. If not, an error message is displayed and the project is exited.

After a database connection is successfully made, we need to use this connection to access the database to perform our data query job.

# 5.18.1.3 Coding for Method 1: Using DataSet-DataAdapter to Query Data

In this section, we show how to create and use the runtime objects to query the data by using the DataSet-DataAdapter method.

Open the LogIn form window by clicking on the View Designer button, and then double-click on the TabLogIn button to open its Click method. Enter the codes shown in Figure 5.73 into this method.

Let's see how this piece of code works.

+   A. Since the query string applied in this application is relatively long, we break it into two substrings. Then we combine these two substrings together using the += operator to form

![](bbox=[0.2, 0.52, 0.9, 0.92])

Figure 5.73 Coding for the TabLogIn button.