# The event handlers for the Depreciation page

```
private void pageRoot_Loaded(object sender, RoutedEventArgs e)
{
    // populate the Life combo box with ints from 1 to 40
    for (int i = 1; i <= 40; i++)
    {
        cboLife.Items.Add(i);
    }
    cboLife.SelectedIndex = 4;
}

private void btnCalculate_Click(object sender, RoutedEventArgs e)
{
    try
    {
        if (IsValidData())
        {
            double cost = Convert.ToDouble(txtInitialCost.Text);
            double salvage = Convert.ToDouble(txtFinalValue.Text);
            lstDepreciation.Items.Clear();
            int life = Convert.ToInt32(cboLife.SelectedItem);
            double dLife = (double)life;

            for (int i = 1; i <= life; i++)
            {
                double period = (double)i;
                double yearlyAllowance =
                    CalculateSYDDepreciation(
                    cost, salvage, dLife, period);
                lstDepreciation.Items.Add(
                    "Year " + i + ": " + yearlyAllowance.ToString("c"));
            }
            txtInitialCost.Focus(FocusState.Programmatic);
        }
    }
    catch (Exception ex)
    {
        MessageDialog msg = new MessageDialog(ex.Message + "\n\n" +
            ex.GetType().ToString() + "\n" +
            ex.StackTrace, "Exception");
        var result = msg.ShowAsync();
    }

    // Call the XAML animation for the list box
    ChangeListColor.Begin();
}
```