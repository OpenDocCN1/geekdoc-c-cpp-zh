# # A Customer Invoice Display application

Now that you've learned some additional skills for working with a DataGridView control, you're ready to see a Customer Invoice Display application that uses some of those skills.

# ## The user interface

Figure 19-13 presents the user interface for the Customer Invoice Display application. As you can see, this application consists of a single form. This form lets the user retrieve the data for a customer by entering a customer ID into the toolbar and then clicking the Get Customer button. The data for the customer is then displayed in the text boxes on the form, and the invoices for the customer are displayed in the DataGridView control. Note that the properties for this control have been set so the user can't add, edit, or delete invoices.

# ## The dataset schema

Figure 19-14 shows the dataset schema for this application. As you would expect, this schema includes the two tables used by the application. The most important thing to notice here is the FillByCustomerID query that's been created for each table adapter. These queries are used to retrieve the appropriate data based on the customer ID the user enters.

Please note, however, that you don't need the FillByCustomerID query for the Invoices tables when you use a Master/Detail form that relates the Customers and Invoices tables. For this application, this FillByCustomerID query will be used just to make the application more efficient. You'll see how this query is used in the code that follows. And you can get some hands-on experience with this by doing exercise 19-2 at the end of this chapter.

# ## The code for the Customer Invoices form

Figure 19-15 presents the code for the Customer Invoices form. The first thing you should notice here is that this form doesn't include a Load event handler. Because of that, no data is loaded into the dataset when the application starts. Instead, when a user enters a customer ID and clicks the Get Customer button, the row for that customer is loaded into the Customers table using the FillByCustomerID query of the Customers table adapter. In addition, any invoices for the customer are loaded into the Invoices table using the FillByCustomerID query of the Invoices table adapter. You can see the code that accomplishes this in the event handler in this figure.