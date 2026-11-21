
## The code for the Customer Maintenance form

Figure 20-12 shows the code for the Customer Maintenance form. Because this form doesn’t contain a Load event handler, no data is displayed when the form is first displayed. Then, the user must enter a customer ID and click the Get Customer button to retrieve the data for a customer or click the Add button to add a new customer.

The event handler for the Click event of the Get Customer button starts by calling the IsPresent and IsInt32 methods in a class named Validator to check that the user entered a customer ID and that the customer ID is an integer. This class contains methods like the ones you saw in the Validator class in chapter 12.

If the customer ID is an integer, this value is passed to a method named GetCustomer. This method calls the GetCustomer method of the CustomerDB class to get the customer with the specified ID. Then, the Customer object that’s returned by this method is stored in a class variable named customer.

Notice that the statement that calls the GetCustomer method of the CustomerDB class is coded within a try-catch statement. That’s because, if a SQL Server error occurs during the execution of this method, the exception is thrown to the calling method. Then, this method must catch the exception. You’ll see this same technique used for all the methods of the database classes that are called by this application.

After it executes the GetCustomer method, the event handler checks if the Customer object contains a null value. If so, a message is displayed indicating that the customer wasn’t found, and a method named ClearControls is called. This method assigns empty strings to the text boxes on the form, disables the Modify and Delete buttons, and activates the Customer ID text box so the user can enter another ID.

If the Customer object doesn’t contain a null value, a method named DisplayCustomer is called to display the properties of the Customer object in the text boxes on the form. This method also enables the Modify and Delete buttons so the user can modify or delete the selected customer. (These buttons are disabled when the form is first displayed, and they’re disabled every time the form is cleared.)

## The code for the Customer Maintenance form

```csharp
public partial class frmCustomerMaintenance : Form
{
    private Customer customer;

    private void btnGetCustomer_Click(object sender, EventArgs e)
    {
        if (Validator.IsPresent(txtCustomerID) &&
            Validator.IsInt32(txtCustomerID))
        {
            int customerID = Convert.ToInt32(txtCustomerID.Text);
            this.GetCustomer(customerID);
            if (customer == null)
            {
                MessageBox.Show("No customer found with this ID. " +
                    "Please try again.", "Customer Not Found");
                this.ClearControls();
            }
            else
                this.DisplayCustomer();
        }
    }

    private void GetCustomer(int customerID)
    {
        try
        {
            customer = CustomerDB.GetCustomer(customerID);
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.Message, ex.GetType().ToString());
        }
    }

    private void ClearControls()
    {
        txtCustomerID.Text = "";
        txtName.Text = "";
        txtAddress.Text = "";
        txtCity.Text = "";
        txtState.Text = "";
        txtZipCode.Text = "";
        btnModify.Enabled = false;
        btnDelete.Enabled = false;
        txtCustomerID.Focus();
    }
}
```

If the user clicks the Add button, the Click event handler for this button displays the Add/Modify Customer form as a dialog box. But first, it sets the public addCustomer field of this form to true so the form will know that a new customer is being added. If the customer is added successfully, the new customer is retrieved from the Add/Modify Customer form. Then, the data for the new customer is displayed on the form and the Modify and Delete buttons are enabled.

The Click event handler for the Modify button is similar. However, it sets the addCustomer field of the Add/Modify Customer form to false to indicate that a customer is being modified. In addition, it sets the public customer field to the current Customer object. That way, the form can display this data without having to retrieve it from the database again.

If the customer is modified successfully, the updated customer is retrieved from the Add/Modify Customer form and the new data for the customer is displayed on the form. If a concurrency error occurs, however, the result of the Add/Modify Customer form is set to DialogResult.Retry. Then, the GetCustomer method is called to retrieve the customer again.

If the customer is found, it means that the concurrency error was caused by another user modifying the customer. In that case, the updated data for that customer is displayed on the form. If the customer isn’t found, however, it means that another user deleted the customer. Then, the ClearControls method is called to clear the text boxes on the form, disable the Modify and Delete buttons, and activate the Customer ID text box.

## The code for the Customer Maintenance form

```csharp
private void DisplayCustomer()
{
    txtName.Text = customer.Name;
    txtAddress.Text = customer.Address;
    txtCity.Text = customer.City;
    txtState.Text = customer.State;
    txtZipCode.Text = customer.ZipCode;
    btnModify.Enabled = true;
    btnDelete.Enabled = true;
}

private void btnAdd_Click(object sender, EventArgs e)
{
    frmAddModifyCustomer addCustomerForm = new frmAddModifyCustomer();
    addCustomerForm.addCustomer = true;
    DialogResult result = addCustomerForm.ShowDialog();
    if (result == DialogResult.OK)
    {
        customer = addCustomerForm.customer;
        txtCustomerID.Text = customer.CustomerID.ToString();
        this.DisplayCustomer();
    }
}

private void btnModify_Click(object sender, EventArgs e)
{
    frmAddModifyCustomer modifyCustomerForm = new frmAddModifyCustomer();
    modifyCustomerForm.addCustomer = false;
    modifyCustomerForm.customer = customer;
    DialogResult result = modifyCustomerForm.ShowDialog();
    if (result == DialogResult.OK)
    {
        customer = modifyCustomerForm.customer;
        this.DisplayCustomer();
    }
    else if (result == DialogResult.Retry)
    {
        this.GetCustomer(customer.CustomerID);
        if (customer != null)
        {
            this.DisplayCustomer();
        }
        else
        {
            this.ClearControls();
        }
    }
}
```

If the user clicks the Delete button, the Click event handler for that button starts by displaying a dialog box to confirm the delete operation. If the operation is confirmed, it calls the DeleteCustomer method of the CustomerDB class to delete the customer. If this method returns false, an error message is displayed indicating that the customer has been updated or deleted and the customer is retrieved again. Then, if the customer is found, the updated data for the customer is displayed. Otherwise, the form is cleared. The form is also cleared if the customer is successfully deleted.

## The code for the Customer Maintenance form

```csharp
private void btnDelete_Click(object sender, EventArgs e)
{
    DialogResult result = MessageBox.Show("Delete " + customer.Name + "?",
        "Confirm Delete", MessageBoxButtons.YesNo,
        MessageBoxIcon.Question);
    if (result == DialogResult.Yes)
    {
        try
        {
            if (!CustomerDB.DeleteCustomer(customer))
            {
                MessageBox.Show("Another user has updated or deleted " +
                    "that customer.", "Database Error");
                this.GetCustomer(customer.CustomerID);
                if (customer != null)
                    this.DisplayCustomer();
                else
                    this.ClearControls();
            }
            else
                this.ClearControls();
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.Message, ex.GetType().ToString());
        }
    }
}

private void btnExit_Click(object sender, EventArgs e)
{
    this.Close();
}
```

## The code for the Add/Modify Customer form

Figure 20-13 shows the code for the Add/Modify Customer form. This form starts by declaring the two public fields that are also used by the Customer Maintenance form.

When the form is first loaded, the Load event handler starts by calling the LoadStateComboBox method. This method uses the GetStates method of the StateDB class to get a generic list that contains State objects. Then, it binds the State combo box on the form to this list.

If a new customer is being added, the Load event handler continues by setting the Text property of the form to “Add Customer” and initializing the State combo box so that no state is selected. Otherwise, it sets the Text property of the form to “Modify Customer” and calls the DisplayCustomerData method. This method displays the current data for the customer on the form. After that, the user can enter the data for a new customer or modify the data for an existing customer.

If the user clicks the Accept button, the Click event handler for this button starts by calling the IsValidData method. This method calls the IsPresent method of the Validator class for each text box to determine if it contains data. It also calls the IsPresent method for the State combo box to be sure that a state is selected.

If the data is valid, the event handler continues by checking whether a customer is being added or modified. If a customer is being added, the customer field is set to a new Customer object and the PutCustomerData method is called. This method sets the properties of the Customer object to the values that the user entered on the form.

Next, the event handler executes the AddCustomer method of the CustomerDB class and assigns the new customer ID that’s returned by this method to the CustomerID property of the Customer object. Then, if no SQL Server error occurs, the DialogResult property of the form is set to DialogResult.OK, which causes the form to be closed and control to be returned to the Customer Maintenance form. Otherwise, the exception is caught and an error message is displayed.

If a customer is being modified, this event handler starts by creating a new Customer object and storing it in the newCustomer variable. Then, it sets the CustomerID property of that object to the CustomerID property of the current Customer object since the customer ID can’t be changed, and it calls the PutCustomerData method to set the rest of the properties. Next, it calls the UpdateCustomer method of the CustomerDB class and passes it both the old and new Customer objects. If a concurrency error occurs, a value of false is returned. In that case, an error message is displayed and the DialogResult property of the form is set to DialogResult.Retry. Otherwise, the new Customer object is assigned to the original Customer object and the DialogResult property is set to DialogResult.OK. In either case, the form is closed.
