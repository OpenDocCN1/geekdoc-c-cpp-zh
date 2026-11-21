# The code for the Customer Maintenance form

```
private void btnDelete_Click(object sender, EventArgs e)
{
    DialogResult result = MessageBox.Show("Delete " + customer.Name + "?",
    "Confirm Delete", MessageBoxButtons.YesNo,
    MessageBoxIcon.Question);
    if (result == DialogResult.Yes)
    {
        try
        {
            if (! CustomerDB.DeleteCustomer(customer))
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
```

```
private void btnExit_Click(object sender, EventArgs e)
{
    this.Close();
}
```