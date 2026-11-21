# A Category Maintenance application

To give you a better idea of how you can use an object data source to update, delete, and insert data, the following topics present an application that maintains the Categories table in the Halloween database. This application is a variation of the Category Maintenance application that was presented in chapter 14.

# The design

Figure 17-12 presents the design for this version of the Category Maintenance application. It uses a GridView control to let the user update and delete category rows and a DetailsView control to insert new category rows. Both the GridView and DetailsView controls are bound to a single ObjectDataSource control. But the DetailsView control is used only in Insert mode, so it isn't used to display, update, or delete existing category rows.

The table in this figure shows the public methods that are provided by the CategoryDB class. These four methods provide the select, update, delete, and insert functions. Since all of these methods are defined as static, an instance of the CategoryDB class doesn't have to be created to access the database.

# The aspx file

The two parts of figure 17-13 show the Default.aspx file for this application. In part 1, you can see the aspx code for the GridView control that displays the category rows. Its Columns collection includes three BoundField columns, named CategoryID, ShortName, and LongName.

In part 2, you can see the aspx code for the ObjectDataSource control. It names CategoryDB as the data access class and Category as the business class. It also provides the names of the select, insert, update, and delete methods that will be used to access the data. Notice that the ConflictDetection property is set to CompareAllValues so optimistic concurrency will be used. You'll see one way to implement optimistic concurrency with an object data source when you see the C# code for this application. Also notice that the OnUpdated and OnDeleted properties both point to the same method. You'll see what this method does when you see the C# code too.

As you can see, parameters are included only for the update method. These parameters are included because the update method requires two parameters: an object that contains the original values and an object that contains the new values. Because these parameters must be given appropriate names as explained earlier, the object data source must include parameters that specify these names. In contrast, the names of the parameters in the insert and delete methods can be anything you like, so they don't have to be defined by the object data source.

You can also see the aspx code for the DetailsView control in part 2. Here, the DefaultMode property is set to Insert so this control is always displayed in Insert mode.