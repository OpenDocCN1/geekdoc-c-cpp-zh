# # A Customer Maintenance application that uses commands

In the topics that follow, you'll see another version of the Customer Maintenance application that was first presented in chapter 18. Unlike the application shown in that chapter, this version doesn't use a dataset and a table adapter. Instead, it uses commands to retrieve, insert, update, and delete rows from the Customers table. Although this presentation is lengthy, it's worth taking the time to go through it because it will give you a thorough understanding of how you build applications with commands.

# ## The user interface

Figure 20-8 presents the user interface for the Customer Maintenance application. As you can see, this application consists of two forms. The Customer Maintenance form lets the user select an existing customer and then displays the information for that customer on the form. Then, the user can click the Modify button to modify the information for the customer or the Delete button to delete the customer. The user can also click the Add button to add a new customer.

If the user clicks the Add or Modify button, the Add/Modify Customer form is displayed. Note that the title of this form changes depending on whether a customer is being added or modified. In this case, the user that was selected in the Customer Maintenance form is being modified.

After entering the appropriate values on the Add/Modify Customer form, the user can click the Accept button or press the Enter key to accept the new or modified customer. Alternatively, the user can click the Cancel button or press the Esc key to cancel the operation.

If the user clicks the Delete button, a dialog box like the one shown in this figure is displayed to confirm the delete operation. Then, if the user confirms the operation, the customer is deleted and the form is cleared.

At this point, you may be wondering why I used two forms to implement the Customer Maintenance application. The answer is that, in the real world, most maintenance applications aren't this simple. In many cases, in fact, the maintenance of a table will be combined with other functions. Even if the table maintenance is provided by a separate application, however, it can be easier to implement the application using two forms because it simplifies the program logic.