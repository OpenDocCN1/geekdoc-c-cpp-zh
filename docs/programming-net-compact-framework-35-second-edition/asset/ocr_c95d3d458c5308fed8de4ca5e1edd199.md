![](bbox=[0.43, 0.09, 0.55, 0.18])

FIGURE 7.6: Display of Unioned Lists

As we just saw, in our LINQ to Datasets application, we use LINQ to extract data from our data set tables, transform it, and bind it to controls. Regarding the non-LINQ functionality of our application, the DataSet class was a great help. As we mentioned in Chapter 6, the data set allows us to persist application data to local storage through its ReadXML and WriteXML methods; and it assists us in delivering changes back to the remote database by providing the data adapter's Update method, a method that relies on the DataRow class's change tracking and primary key capabilities to build the necessary data modification statements.

What data sets do not provide is a central location for business logic. We cannot make the data set validate user input, for there is no way to tell a data set that “WA state driver’s license numbers must be one letter, followed by six letters or “s, followed by three digits, followed by two letters” or “No one is allowed to have more than four books checked out of this lending library at a time.”

Providing a central location for business logic is a job for business objects. Who better to validate customer ID than the Customer class itself? Who better to specify the calculation of an order’s net value than the Order class? So, let us transition our application to use business objects, for doing so will provide us with a way to illustrate the use of LINQ to Objects.

# 7.2.2 LINQ to Objects

To cover LINQ to Objects, we will modify the sample application. The new version will

+   1. Still use ADO.NET classes to retrieve data from a SQL Server database
+   2. Convert the retrieved data into business objects of our own class design; classes that could be ported without change to a Web or desktop version of the application
+   3. Use LINQ to Objects, both (1) in the binding of data between our business objects and our UI controls and (2) in the definition of our business objects