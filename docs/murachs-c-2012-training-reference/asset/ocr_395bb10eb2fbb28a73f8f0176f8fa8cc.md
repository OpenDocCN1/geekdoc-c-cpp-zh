# The user interface for the Customer Maintenance application

![](bbox=[0.123, 0.113, 0.453, 0.258])

# The code for the application

```
private void Form1_Load(object sender, EventArgs e)
{
    try
    {
        this.statesTableAdapter.Fill(this.mmabooksDataSet.States);
        stateComboBox.SelectedIndex = -1;
    }
    catch (SqlException ex)
    {
        MessageBox.Show("Database error # " + ex.Number +
            ": " + ex.Message, ex.GetType().ToString());
    }
}

private void fillByCustomerIDToolStripButton_Click(object sender, EventArgs e)
{
    try
    {
        int customerID = Convert.ToInt32(customerIDToolStripTextBox.Text);
        this.customersTableAdapter.FillByCustomerID(
            this.mmabooksDataSet.Customers, customerID);

        if (customersBindingSource.Count == 0)
            MessageBox.Show("No customer found with this ID. " +
                "Please try again.", "Customer Not Found");
    }
    catch (FormatException)
    {
        MessageBox.Show("Customer ID must be an integer.", "Entry Error");
    }
    catch (SqlException ex)
    {
        MessageBox.Show("Database error # " + ex.Number +
            ": " + ex.Message, ex.GetType().ToString());
    }
}

private void bindingNavigatorCancelItem_Click(object sender, EventArgs e)
{
    this.customersBindingSource.CancelEdit();
}
```