# # Perspective

Now that you've completed this chapter, you should be able to use data sources and datasets to develop substantial database applications. You should also realize how quickly you can prototype these applications. But if you do the exercises that follow, which guide you through the development of the chapter applications from scratch, you should start to see that using data sources isn't quite as easy as it may at first appear. Because of that, you may want to use other techniques to develop more complex database applications. In the next chapter, for example, you'll learn the basics of developing applications by writing your own ADO.NET code.

# ## Terms

+   - parameterized query
+   - Master/Detail form

# # Exercise 19-1 Build the Customer Maintenance application

This exercise will guide you through the development of the application in figure 19-8. You'll learn a lot by doing that.

# ### Build the user interface

+   1. Start a new project named CustomerMaintenance in the C:\C# 2012\Chapter 19 directory. Then, add the MMABooks.mdf file in the C:\C# 2012\Database directory to the project, and create a data source that includes all the columns in the Customers and States tables. Be sure to change the “Copy to Output Directory” property of the database file to “Copy if newer”.
+   2. Change the control that's associated with the State column of the Customers table to a combo box. Then, drag the Customers table onto the form so that detail controls are generated, but leave enough room at the top for two toolbars. Rearrange the controls and change any required properties so those controls look like the ones in figure 19-8.
+   3. Use the procedure in figure 19-2 to bind the State combo box on the form to the States table in the data source. Then, set the DropDownStyle property for the combo box to DropDownList, and set its (DataBindings) – Text property to None.
+   4. Test the application to see how this user interface works. If the state that's displayed for the first customer is incorrect, it's because the Customers table is loaded before the States table. That means that the first customer is displayed before the binding defined by the State combo box is applied. To correct this problem, end the application and switch the statements in the Load event handler for the form so the States table is loaded first.