![](bbox=[0.12, 0.07, 0.88, 0.38])

FIGURE 19.12 Use Solution Properties to set the startup projects for the Visual Studio solution.

# Create the Files for the Customer Views and Controller

The Web Site template includes a home and about page. We are going to ignore these items for now and create our own customer views and a related controller for handling requests. The following walks you through the process of creating the basic files you will need:

+   1. Using the `WebApiClient` project, open Solution Explorer, right-click the `Views` folder, and choose Add, New Folder. Name the new folder `Customer`.
+   
+   2. Right-click the newly created folder and choose Add, New Item. From the Add New Item dialog, select ASP.NET 5 on the left. Select the template MVC View Page. Name the page `Index.cshtml` and click the Add button.
+   
+   Visual Studio will create and open this page. We will use this page momentarily to show a list of customers and allow access to the Create and Edit actions.
+   
+   3. Repeat Steps 1–3 for adding pages for `Edit.cshtml` and `Create.cshtml`. We will enable the Edit page to allow a user to edit an existing customer or delete it. The Create page will allow a user to create a new customer.
+   
+   4. Finally, add the controller. Right-click the `Controllers` folder in Solution Explorer and choose Add, New Item. From the Add New Item dialog, select the template MVC Controller Class. Name the class `CustomerController.cs`.

The last step is to code the three views (Index, Create, Edit), the controller, and any related JavaScript we want to use. We discuss each view and the corresponding jQuery and controller code in the upcoming sections.