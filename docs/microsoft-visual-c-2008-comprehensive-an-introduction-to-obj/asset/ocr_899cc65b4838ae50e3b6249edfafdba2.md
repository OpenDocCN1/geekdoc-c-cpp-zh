2. Modify the `recordsButton_Click()` method, as shown in the shaded sections of Figure 14-42. Delete the declaration of the constant `HIGHPRICE` and replace it with a statement that accepts entered text from the `TextBox` and converts it to an `int`. Change the selection criterion from less than the constant `HIGHPRICE` to less than or equal to the value entered by the user. Also, add the price to the output in the `ListBox`, which will make it easier for you to confirm that the correct cars were selected for the `inexpensiveCars` collection.

```
private void recordsButton_Click(object sender, EventArgs e)
{
    int highprice = Convert.ToInt32(priceTextBox.Text);
    this.tblCarsTableAdapter.Fill(
    (this.honestRalphsUsedCarsDataSet.tblCars);
    var inexpensiveCars =
    from c in this.honestRalphsUsedCarsDataSet.tblCars
    where c.Price <= highprice
    select c;
    foreach (var c in inexpensiveCars)
    inexpensiveCarsBox.Items.Add(
    (c.ID + " - " + c.ModelYear + " " + c.Make +
    " $" + c.Price);
}
```

Figure 14-42 The `recordsButton_Click()` method that allows user data entry

3. Save and execute the program. Depending on the value you type into the `TextBox`, the output will look similar to Figure 14-43.

![](bbox=[0.46, 0.58, 0.81, 0.88])

Figure 14-43 Typical execution of application that contains the method in Figure 14-42