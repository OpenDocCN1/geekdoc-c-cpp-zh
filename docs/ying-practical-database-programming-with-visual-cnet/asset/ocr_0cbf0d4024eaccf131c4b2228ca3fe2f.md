![](bbox=[0.105, 0.102, 0.595, 0.368])

Figure 7.1 Modified Faculty Form window.

# 7.2.2.1 Modify Faculty Form Window

Since we have two methods to perform the data updating or deleting, we need to add one more control to the Faculty Form window to enable users to select each of these two methods as the project runs. Add a combobox control named ComboMethod to the upper-left corner of the Faculty Form window, which is shown in Figure 7.1.

Also we need to change the five label controls located inside the Faculty Information GroupBox to five textbox controls because we need to change the faculty information by entering new data into those textboxes. Besides these five textbox controls, add one more textbox into this GroupBox and name it as txtName for the faculty_name column in the Faculty table. This new textbox is used to hold the updating Faculty Name information. The modified Faculty Form window is shown in Figure 7.1.

Another advantage of using this Faculty Form as our user interface to perform the data updating and deleting is that we don't even need to use a searching process to find the data items to be updated or deleted from the database. Instead, we can first get the data to be updated or deleted by performing a data query using the Select button's Click method. Then we can easily update or delete that data by modifying any piece of information that is related to that data and stored in the associated textbox in the Faculty Form window.

# 7.2.2.2 Bind Data for All Textboxes of Faculty Form Window

This data binding is necessary since we need to call the Select button's Click method to execute the data query when we perform the data validations for data inserting, updating, and deleting later. Open the Faculty Form window if it is not opened, and then select the first textbox Faculty ID, which we just added. Go to the Properties window and expand the (DataBindings) item to the Text property, and then click on the drop-down arrow that to next to the Text property to open the Add Project Data Source dialog box. Select the faculty_name from the list by clicking on it, which is shown in Figure 7.2a. In this