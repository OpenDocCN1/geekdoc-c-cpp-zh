![](bbox=[0.34, 0.095, 0.66, 0.375])

FIGURE 6.5: Three Ways to Designate Which Row to Display

is automatically reflected in the single-item controls. In our example, the binding is done in the form's Load event handler, as shown here:

```
```
// Bind the ComboBox with the Product names.
comboProductIDs.DisplayMember = strPKDesc;
comboProductIDs.ValueMember = strPKName;
comboProductIDs.DataSource = dtbProducts;
comboProductIDs.SelectedIndex = 0;

// Bind the DataTable's columns to the text boxes.
textProductID.DataBindings.Add
    ("Text", dtbProducts, strPKName);
textProductName.DataBindings.Add
    ("Text", dtbProducts, strPKDesc);
textCategoryName.DataBindings.Add
    ("Text", dtbProducts, strPKDesc);
```
```

When the user taps on an entry in the combo box, that row is displayed in the text boxes. If the user enters new values in the text boxes, those values are updated in the data set as soon as the user selects a new row; and the validation events for the text box fire before the row is updated. What more could we want?

When writing the code to do data binding, set the DisplayMember property prior to setting the DataSource property. Setting the DataSource property causes things to happen, some of them visible to the user. Therefore, you want everything in place before setting the DataSource property. To