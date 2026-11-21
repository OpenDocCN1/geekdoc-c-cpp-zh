# The code for the Customer Maintenance form

```
```csharp
private void btnDelete_Click(object sender, EventArgs e)
{
    DialogResult result =
        MessageBox.Show("Delete " + selectedCustomer.Name + "?",
        "Confirm Delete", MessageBoxButtons.YesNo,
        MessageBoxIcon.Question);
    if (result == DialogResult.Yes)
    {
        try
        {
            MMABooksEntity.mmaBooks.Customers.Remove(selectedCustomer);
            MMABooksEntity.mmaBooks.SaveChanges();
            txtCustomerID.Text = "";
            this.ClearControls();
        }
        catch (DbUpdateConcurrencyException ex)
        {
            ex.Entries.Single().Reload();
            if (MMABooksEntity.mmaBooks.Entry(selectedCustomer).State ==
                EntityState.Detached)
            {
                MessageBox.Show("Another user has deleted " +
                    "that customer.", "Concurrency Error");
                txtCustomerID.Text = "";
                this.ClearControls();
            }
            else
            {
                MessageBox.Show("Another user has updated " +
                    "that customer.", "Concurrency Error");
                this.DisplayCustomer();
            }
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
}
```
```