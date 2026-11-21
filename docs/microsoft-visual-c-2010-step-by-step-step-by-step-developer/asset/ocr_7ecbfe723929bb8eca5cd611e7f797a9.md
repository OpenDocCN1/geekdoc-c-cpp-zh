+   2. Add the following Reset method, shown in bold type, to the MainWindow class:

```
public partial class MainWindow : Window
{
    ...
    public void Reset()
    {
        firstName.Text = String.Empty;
        lastName.Text = String.Empty;
    }
}
```

These two statements in this method ensure that the firstName and lastName text boxes are blank by assigning an empty string to their Text property.

You also need to initialize the properties for the remaining controls on the form and populate the towerNames combo box and the methods list box.

If you recall, the towerName combo box will contain a list of all the bell towers in the Middleshire district. This information would usually be held in a database, and you would write code to retrieve the list of towers and populate the ComboBox. For this example, the application will use a hard-coded collection. A ComboBox has a property called Items that contains a list of the data to be displayed.

+   3. Add the following string array called towers, shown in bold type, which contains a hard-coded list of tower names, to the MainWindow class:

```
public partial class MainWindow : Window
{
    private string[] towers = { "Great Shevington", "Little Mudford",
        "Upper Guntree", "Dowley Hatch" };
    ...
}
```

+   4. Add the following statements shown in bold type to the end of the Reset method. This code clears the towerNames combo box (which is important because otherwise you could end up with many duplicate values in the list) and adds the towers found in the towers array. A combo box contains a property called Items that contains a collection of items to display. The statement after the foreach loop causes the first tower to be displayed as the default value:

```
public void Reset()
{
    ...
    towerNames.Items.Clear();
    foreach (string towerName in towers)
    {
        towerNames.Items.Add(towerName);
    }
    towerNames.Text = towerNames.Items[0] as string;
}
```