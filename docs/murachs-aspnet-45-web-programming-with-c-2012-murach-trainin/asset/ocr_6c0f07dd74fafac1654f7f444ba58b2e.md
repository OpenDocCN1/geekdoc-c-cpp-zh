# # Exercise 16-1 Create a Customer List application

In this exercise, you'll use a ListView control to create a simple customer list that provides for sorting and paging.

+   1. Open the Ex16CustomerList application in the aspnet45_cs directory. This application contains the starting page of the database, image, and style sheet used by the page.
+   
+   2. Add a ListView control to the main division of the page, and create a data source that retrieves the LastName, FirstName, State, City, and PhoneNumber columns from the Customers table, sorted by last name.
+   
+   3. Display the Configure ListView dialog box, make sure Grid layout is selected, select the Blues style, enable paging, and select the Numeric Pager item from the drop-down list that becomes available.
+   
+   4. Run the application to see how the ListView control looks, and experiment with the buttons in the DataPager control to see how they work.
+   
+   5. Replace the literal text for the LastName, State, and City columns with link buttons. Add a CommandName attribute to each link button with the value "Sort", and add a CommandArgument attribute whose value is the name of the column to be sorted.
+   
+   6. Run the application again, and make sure that the sorting works correctly.
+   
+   7. Switch to Source view, and delete the EditItem, InsertItem, and SelectedItem templates since they aren't used by this application.
+   
+   8. Locate the Layout template, and add a class attribute to each th element with the value "left". This will left-align the headers.
+   
+   9. Locate the Item template, and add a class attribute to each td element with the values "lastname", "firstname", "state", "city", and "phone" respectively. Do the same for the AlternatingItem template. This will set the widths for the columns.
+   
+   10. Run the application one more time to see how it looks.