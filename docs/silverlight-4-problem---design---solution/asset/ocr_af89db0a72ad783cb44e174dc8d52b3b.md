Getting started with the Entity Framework is very similar to using LINQ to SQL:

+   1. Create a new Silverlight Application project and from the main ASP.NET web project, add a new item to the project using the ADO.NET Entity Data Model template, as shown in Figure 2-13. The Entity Data Model Wizard appears asking you to choose from the option of generating from a database or creating a new empty model. This example generates from the database.

![](bbox=[0.15, 0.23, 0.88, 0.63])

FIGURE 2-13

+   2. Select database connection information and decide if the connection string should be stored in the web.config file. Figures 2-14 and 2-15 outline both of these steps. In this case, just go ahead and connect to the FitnessTrackerPlus.mdf file located in the App_Data folder of the project. You are presented with the option to choose the database objects that you wish to include in the data model, as shown in Figure 2-16.