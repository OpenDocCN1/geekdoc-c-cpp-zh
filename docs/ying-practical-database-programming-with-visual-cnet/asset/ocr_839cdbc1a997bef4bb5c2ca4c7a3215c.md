through the Application property of the HttpContext class in the server side and is faster than storing and retrieving information in a database.

+   F. First, we need to check whether this database connection has been done. If it has, we need first to disconnect this connection by using the Close() method.

+   G. Then we can call the Open() method to set up the database connection.

+   H. By checking the database connection state property, we can confirm the connection we did. If the connection state is not equal to Open, which means that the database connection has failed, a warning message is displayed and the procedure is exited.

One significant difference in using the Message box to display some debugging information in the Web form is that you cannot use a Message box as you did in the Windows-based applications. In the Web form development, no Message box is available, and you can only use the JavaScript alert() method to display a Message box in ASP.NET. Two popular objects are widely utilized in the ASP.NET Web applications: The Request and the Response objects. The ASP Request object is used to get information from the user, and the ASP Response object is used to send output to the user from the server. The Write() method of the Response object is used to display the message sent by the server. You must add the script tag <script>....</script> to indicate that the content is written in Javascript language.

Now let's perform the coding for the LogIn button's Click method. The function of this piece of code is to access the LogIn table located in our sample SQL Server database based on the username and password entered by the user to try to find the matched logon information. Currently, since we have not created our next page—Selection page—we just display a Message box to confirm the success of the logon process if it is. Click on the View Design button from the Solution Explorer window and then double-click on the LogIn button to open its Click method. Enter the codes shown in Figure 8.8 into this method.

Let's take a closer look at this piece of code to see how it works.

+   A. An SQL query statement is declared first since we need to use this query statement to retrieve the matched username and password from the LogIn table. Because this query statement is relatively long, we split it into two substrings.

+   B. All data objects related to the SQL Server Data Provider are created here, such as the Command object and DataReader object.

+   C. The Command object is initialized and built by assigning it with the Connection object, commandType, and Parameters collection properties of the Command class. The Add() method is utilized to add two actual dynamic parameters to the Parameters collection of the Command class.

+   D. The ExecuteReader() method of the Command class is executed to access the database, retrieve the matched username and password, and return them to the DataReader object.

+   E. If the HasRows property of the DataReader is true, at least one matched username and password has been found and retrieved from the database. A successful message is created and sent back from the server to the client to display it in the client browser.

+   F. Otherwise, no matched username or password has been found from the database, and a warning message is created and sent back to the client and displayed in the client browser.

+   G. The used objects such as the Command and the DataReader are released.