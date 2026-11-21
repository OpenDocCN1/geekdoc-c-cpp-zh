# Add code to display the invoice data

+   4. Open the Invoice and InvoiceDB classes and review the code that they contain. In particular, notice that the GetInvoices method in the InvoiceDB class gets invoices from a text file named Invoices.txt and returns them in a List<Invoice> object.

+   5. Add an event handler for the Load event of the form. Then, use the GetInvoices method to get the list of invoices, and store this list in a variable.

+   6. Define a query expression that returns all the invoices from the invoice list and sorts them by invoice total in descending sequence. Include a select clause in this query expression that selects entire invoices.

+   7. Use a foreach statement to execute the query and load the results into the ListView control.

+   8. Run the application to see how it works. Make any necessary corrections, and then end the application.

+   9. Modify the select clause in the query expression so the query returns only the fields needed by the form. Then, run the application again to be sure it still works.

# Enhance the application to include customer information

+   10. Open the Customer and CustomerDB classes and review the code they contain. Note that the GetCustomers method in the CustomerDB class gets customers from a text file named CustomersX23.txt and returns them in a List<Customer> object.

+   11. Add another column at the beginning of the ListView control for displaying the customer name. (To get this column to display before the other columns, you’ll need to set its DisplayIndex property to 0.) Then, add a statement to the Load event handler of the form that uses the GetCustomers method of the CustomerDB class to get a list of customers, and store the list in a variable.

+   12. Modify the query expression so it joins the data in the customer list with the data in the invoice list, so it sorts the results by invoice total within customer name, and so only the fields that are needed by the form are returned by the query.

+   13. Modify the foreach statement so it adds the customer name to the ListView control, but don’t worry about not repeating the customer name.

+   14. Run the application to make sure it works correctly. When you’re done, close the solution.