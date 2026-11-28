# Figure 11-67 Creating a Details view on the form

![](bbox=[0.246, 0.12, 0.885, 0.46])

# Figure 11-68 Form resized and Close button placed

![](bbox=[0.435, 0.505, 0.705, 0.72])

**Step 12:** Switch your view back to the MainForm form in the Designer. Double-click the `showDetailsButton` control, and complete its Click event handler, as shown in lines 37–44 of Program 11-3. Let’s take a closer look at the code:
Line 38: This statement creates an instance of the `DetailsForm` class, referenced by the `details` variable.
Line 41: This statement displays the DetailsForm form. The user will be able to make changes to the product data using the DetailsForm and save those changes to the database.
Line 44: This statement calls the table adapter’s `Fill` method, passing the dataset as an argument. As a result, the dataset will be filled with the current contents of the `Product` table, and the DataGridView control’s contents will be updated.