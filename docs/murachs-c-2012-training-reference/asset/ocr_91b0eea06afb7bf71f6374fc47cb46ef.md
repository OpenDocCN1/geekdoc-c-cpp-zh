# The code for the Add/Modify Customer form

```
private void btnAccept_Click(object sender, EventArgs e)
{
    if (IsValidData())
    {
        if (addCustomer)
        {
            Customer newCustomer = new Customer();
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
```