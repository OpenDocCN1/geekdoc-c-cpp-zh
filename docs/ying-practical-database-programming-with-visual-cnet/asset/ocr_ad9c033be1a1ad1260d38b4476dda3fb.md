![](bbox=[0.12, 0.1, 0.82, 0.63])

Figure 9.12 Modified coding to test the connection string.

Now you can run the project by clicking on the Start Debugging button. Click the HelloWorld method from the built-in Web interface, and then click on the Invoke button to execute that method to test our database connection.

A successful message should be displayed if this connection is fine. Click on the OK button on the message box, and you can get the returned result from the execution of the method HelloWorld.

An issue is that when you run this project, it may take a little while to complete this database connection. The reason for that is because the MessageBox() is used, and it is displayed behind the current Web page when it is activated. So you need to move the current page by dragging it down and then you can find that MessageBox. Click on OK to that MessageBox, and the project will be continued and the running result can be displayed.

Another issue is that this piece of code is only used for the testing purpose, and we will modify this piece of code and place it into a user-defined function called SQLConn() later when we develop our real project.