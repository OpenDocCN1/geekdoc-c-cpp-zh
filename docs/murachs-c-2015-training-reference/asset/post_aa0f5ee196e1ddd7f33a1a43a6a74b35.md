
## The code for the Add/Modify Customer form

```csharp
public partial class frmAddModifyCustomer : Form
{
    public bool addCustomer;
    public Customer customer;

    private void frmAddModifyCustomer_Load(object sender, EventArgs e)
    {
        this.LoadStateComboBox();
        if (addCustomer)
        {
            this.Text = "Add Customer";
            cboStates.SelectedIndex = -1;
        }
        else
        {
            this.Text = "Modify Customer";
            this.DisplayCustomer();
        }
    }

    private void LoadStateComboBox()
    {
        List<State> states = new List<State>();
        try
        {
            states = StateDB.GetStates();
            cboStates.DataSource = states;
            cboStates.DisplayMember = "StateName";
            cboStates.ValueMember = "StateCode";
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.Message, ex.GetType().ToString());
        }
    }

    private void DisplayCustomer()
    {
        txtName.Text = customer.Name;
        txtAddress.Text = customer.Address;
        txtCity.Text = customer.City;
        cboStates.SelectedValue = customer.State;
        txtZipCode.Text = customer.ZipCode;
    }

    private void btnAccept_Click(object sender, EventArgs e)
    {
        if (IsValidData())
        {
            if (addCustomer)
            {
                customer = new Customer();
                this.PutCustomerData(customer);
                try
                {
                    customer.CustomerID = CustomerDB.AddCustomer(customer);
                    this.DialogResult = DialogResult.OK;
                }
                catch (Exception ex)
                {
                    MessageBox.Show(ex.Message, ex.GetType().ToString());
                }
            }
            else
            {
                Customer newCustomer = new Customer();
                newCustomer.CustomerID = customer.CustomerID;
                this.PutCustomerData(newCustomer);
                try
                {
                    if (! CustomerDB.UpdateCustomer(customer, newCustomer))
                    {
                        MessageBox.Show("Another user has updated or " +
                            "deleted that customer.", "Database Error");
                        this.DialogResult = DialogResult.Retry;
                    }
                    else
                    {
                        customer = newCustomer;
                        this.DialogResult = DialogResult.OK;
                    }
                }
                catch (Exception ex)
                {
                    MessageBox.Show(ex.Message, ex.GetType().ToString());
                }
            }
        }
    }

    private bool IsValidData()
    {
        return
            Validator.IsPresent(txtName) &&
            Validator.IsPresent(txtAddress) &&
            Validator.IsPresent(txtCity) &&
            Validator.IsPresent(cboStates) &&
            Validator.IsPresent(txtZipCode);
    }

    private void PutCustomerData(Customer customer)
    {
        customer.Name = txtName.Text;
        customer.Address = txtAddress.Text;
        customer.City = txtCity.Text;
        customer.State = cboStates.SelectedValue.ToString();
        customer.ZipCode = txtZipCode.Text;
    }
}
```

## Perspective

In this chapter, you were introduced to another way of developing database applications. Instead of using data sources and datasets, you learned how to use code to create and work with connections, commands, and data readers. When you work this way, your code has to do all of the functions that are done by the table adapter when you use data sources and datasets. This means that you have to write more code, but it also means that you have complete control over how the data is processed.

## Terms

- parameter
- parameterized query
- named variable
- scalar value
- aggregate value
- action query

## Exercise 20-1 Build the Customer Maintenance application

For this exercise, you’ll develop the Customer Maintenance application presented in figure 20-8. To make that easier for you to do, we’ll give you the two forms for the project as well as the business classes and the Validator class. That way, you’ll just need to create the database classes.

### Review the application

- 1. Open the application in the C:\C# 2015\Chapter 20\CustomerMaintenance directory and review the code for the forms and classes. Notice that some of the statements in the forms have been commented out. These are the statements that call the methods of the database classes that you’ll create.
- 2. Run the application, enter 27 in the Customer ID text box, and click the Get Customer button. When you do, an error message will be displayed indicating that the customer wasn’t found. That’s because the application doesn’t include the code to retrieve the customer. Respond to the dialog box and then end the application.

### Write the code to retrieve a customer

- 3. Add a class named MMABooksDB to the project. Then, add a method named GetConnection to this class, and add code like that shown in figure 20-11 to this method. For this to work, you’ll also need to add a using directive for the System.Data.SqlClient namespace at the beginning of the class.

> Note: If you’re not using SQL Server Express LocalDB and you completed any of the exercises for chapter 18 or 19, you can get the connection string you need from one of those projects. To do that, display the dataset schema for the project in the Dataset Designer, select the table adapter for a table, and expand the Connection group in the Properties windows to see the ConnectionString property that was generated.

- 4. Add another class named CustomerDB to the project, and add using directive for the System.Data and System.Data.SqlClient namespaces to this class.

- 5. Add a method named GetCustomer to the CustomerDB class. This method should receive the customer ID of the customer to be retrieved, and it should return a Customer object for that customer. Add the code for this method as shown in part 1 of figure 20-10, but try to do that without looking at this figure.

- 6. Display the code for the Customer Maintenance form, and remove the comment from the statement in the GetCustomer method that calls the GetCustomer method of the CustomerDB class. Then, run the application and try to display the data for customer number 27. If this doesn't work, modify your code until it does.

- 7. Click the Modify button to display the Modify Customer form, and notice that no value is displayed in the State combo box. Drop-down the combo box list to see that it doesn't contain any items. That's because you haven't added the code to retrieve the list of states. Click the Cancel button to return to the Customer Maintenance form and then end the application.

### Write the code to retrieve the list of states

- 8. Add a class named StateDB to the project, and add a using directive for the System.Data.SqlClient namespace to this class.

- 9. Add a method named GetStates to the StateDB class. This method should return a List<> of State objects. Add the code for this method as shown in figure 20-11, but again, try to do that without looking at this figure.

- 10. Display the code for the Add/Modify Customer form, and remove the comment from the statement in the LoadStateComboBox method that calls the GetStates method. Then, run the application, display the data for customer number 27, and click the Modify button. This time, the correct state should be displayed for the customer and the State combo box should be populated with a list of all the states. However, you still can't modify the data for the customer because you haven't added the code to do that. Cancel out of the Modify Customer form and then end the application.

### Write the code to modify a customer

- 11. Add a method named UpdateCustomer to the CustomerDB class. This method should receive two Customer objects. The first one should contain the original customer data and should be used to provide for optimistic concurrency. The second one should contain the new customer data and should be used to update the customer row. This method should also return a Boolean value that indicates if the update was successful. Add the code for this method using figure 20-10 as a guide if necessary.
