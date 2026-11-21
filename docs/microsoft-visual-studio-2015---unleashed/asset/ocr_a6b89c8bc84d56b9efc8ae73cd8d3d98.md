![](bbox=[0.123, 0.066, 0.879, 0.412])

# FIGURE 17.21 Use the database tools to create the AspNet5Unleashed database and the Customer table.

+   4. Right-click the Id property and choose Properties. Set this primary key as an Identity column with an Identity Seed of 1 and an Identity Increment of 1. See the right side of Figure 17.21 as an example.
+   
+   5. Click the Update button on the table designer to update the database. This brings up the Preview Database Updates dialog. If all looks right, click the Update Database button to submit your changes. You should see the changes as they are being made inside the Data Tools Operations window. Note that Visual Studio will ask you if you want to save the .sql script file. This is not necessary for most workflows as you can always regenerate this if necessary.

You should now have a database, a data context class, and a class that represents your data model. Entity Framework should also now be configured to connect to and work with your database. The next step is to write a controller for handling requests for customer data and views.

# Developing Controllers

An ASP.NET 5 MVC controller handles user requests to your site. Recall that the routing engine uses the URL convention to route a request to your controller and on to a method on that controller. For example, a request for ./customer/edit/5 will, by default, route to your CustomerController.Edit(id) method; the value 5 will be passed as the id parameter.

The controller method is then responsible for connecting the request to your model and returning the appropriate view result. The Edit(id) method, for example, will likely use a DbContext (created in the prior section) to find a specific customer from the database.