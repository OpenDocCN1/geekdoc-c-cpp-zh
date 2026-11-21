# # Exercise 4-1 Build the Shopping Cart application

This exercise guides you through the process of building a Shopping Cart application like the one that's presented in this chapter. To save time, though, you'll start from a web application that has the folders and files for the images, database, non-page classes, and style sheets needed by the application.

# ## Open the web application and review its folders and files

+   1. Open the web application named Ex04Cart in the C:\aspnet46_cs directory. Then, run the application to see that an error message is displayed in the browser, which means the starting page hasn't been set. Stop the application and set the starting page to the Order form.
+   2. Run the application again. When the Order page is displayed, click on the Go to Cart button to go to the Cart page. Note that both forms have all of the controls that are required, but only the Go to Cart button works.
+   3. Stop the application, return to Visual Studio, and review the folders and files. Note that the Models folder contains the three class files that this application uses, the App_Data folder contains a SQL Server database (Halloween.mdf), and the Content folder contains the Bootstrap style sheets and a custom style sheet named site.css. Note also that the aspx files for the web forms include all of the controls including the validation controls, but their code-behind files contain only starts for the Page_Load method.
+   4. Open the Web.config file and note that unobtrusive validation has been turned off for the entire web application with the Web.config setting shown in figure 2-13 of chapter 2.

# ## Build out the Order page

+   5. Open the Order form in Source view.
+   6. Add a SqlDataSource control right after the code for the drop-down list, and configure the data source to get product data from the Halloween database as shown in figures 4-8 and 4-9. Use HalloweenConnection as the name of the connection string for the database, and click on the Test Query button in the last step to see the data that's returned by the data source.
+   7. Switch to Design view and display the smart tag menu for the drop-down list. Then, set Enable AutoPostBack to True, and bind the drop-down list to the data source as described in figure 4-10. If necessary, click the Refresh Schema link so you can see the field names in the drop-down lists of the dialog box.
+   8. Run the application to see how the drop-down list works. Now, you should be able to select a product from the list. Although the page will post back when you do that, nothing else will happen. Stop the application and return to Visual Studio.