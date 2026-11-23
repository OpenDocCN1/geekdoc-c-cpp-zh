
![](img/f685298421d5753c51fd9d68f58028f7_286_0.png)

In this section, I will reuse showcase the Click event for Save, Add New (associate with New command), Delete, Edit (associate with Open command), Display (associate with Find command), Print and Close buttons as table below.

| Properties | Button | Description |
| :--- | :--- | :--- |
| Close | Close | Gets the value that represents the Close command. |
| Delete | Delete | Gets the value that represents the Delete command. |
| Find | Display | Gets the value that represents the Find command. |
| New | Add New | Gets the value that represents the New command. |
| Open | Edit | Gets the value that represents the Open command. |
| Save | Save | Gets the value that represents the Save command. |
| Custom | Export | Gets the value that represents the Export command. |

Now, let's perform the following steps to achieve CommandBinding for Display, Save and Delete buttons.

## 3.1. Display Button

Firstly, you will create bindings for the commands just as for the application commands by using CommandBinding, here is example shows commands for Find as follows.

### CommandBinding - XAML Code

```xml
<Window.CommandBindings>
    <CommandBinding
        Command="ApplicationCommands.Find"
        Executed="ExecuteFind"
        CanExecute="CanExecuteFind"/>
</Window.CommandBindings>
```

Secondly, you can implement ExecuteFind method as follows.

### ExecuteFind method – C# Code

```csharp
private void ExecuteFind(object sender, ExecutedRoutedEventArgs e)
{
    // Call DisplayData method to find match records and display on control
    DisplayData();
}
```

And here is example shows CanExecuteFind method.

### CanExecuteFind method – C# Code

```csharp
private void CanExecuteFind(object sender, CanExecuteRoutedEventArgs e)
{
    e.CanExecute = true;
}
```

As already explained, current project is copied from available project, you just rename the buttonDisplay_Click event handler method to DisplayData method and what you do is call this method in ExecuteFind method.

In this case, now buttonDisplay_Click event handler method is DisplayData method as follows.

### DisplayData method – C# Code

```csharp
private void DisplayData ()
{
    // Initializes the Entity Data Model name ERP EF
    ERPEF entity = new ERPEF ();
    // Assign list of employees to listview control by ItemsSource property
    listViewData.ItemsSource = entity.Employees.ToList ();
}
```

Revises some code snippet is really simple and once you've done it, you can use your own commands just replace Click event by Command in XAML code.

The following is an example of using command where buttonDisplay button applies.

### buttonDisplay - XAML Code

```xml
<Button
    x:Name="buttonDisplay"
    Command="Find"
    Content="Display" Margin="10,466,0,0"
    HorizontalAlignment="Left"
    VerticalAlignment="Top"
    Width="75" Height="34"
/>
```

Finally, once you define the above examples, and run the program in Visual Studio you will see the following screenshot.

![](img/f685298421d5753c51fd9d68f58028f7_289_0.png)

## 3.2. Save Button

As usual I define the Commanding for buttonDisplay. You can define CommandBinding in CommandBindings for buttonSave as follows.

### Example 1: XAML Code

```xml
<Window.CommandBindings>
    <CommandBinding
        Command="ApplicationCommands.Save"
        Executed="ExecuteSave"
        CanExecute="CanExecuteSave"/>
    <CommandBinding
        Command="ApplicationCommands.Find"
        Executed="ExecuteFind"
        CanExecute="CanExecuteFind"/>
</Window.CommandBindings>
```

Next, you must implement ExecuteSave and CanExecuteSave methods, but remember to call SaveData method in ExecuteSave method as follows.

### ExecuteSave method – C# Code

```csharp
public void ExecuteSave (object sender, RoutedEventArgs e)
{
    try
    {
        // Initializes the Entity Data Model name ERP EF
        using (ERPEF entity = new ERPEF ())
        {
            if (labelId.Content != null &&
                labelId.Content.ToString() != "")
            {
                int employeeId = Convert.ToInt32(labelId.Content);
                // Use LINQ method and Lambda expression to get
                // specific employee then update value to properties
                var employee =
                entity.Employees.SingleOrDefault (
                n => n.EmployeeId == employeeId
                );
                employee.FirstName = textBoxFirstName.Text;
                employee.LastName = textBoxLastName.Text;
                employee.Address = textBoxAddress.Text;
                employee.DateOfBirth = DateOfBirth.SelectedDate;
                employee.Telephone = textBoxTelephone.Text;
                employee.Cellphone = textBoxCellphone.Text;
                employee.Email = textBoxEmail.Text;
                employee.StateCode =
                Convert.ToString(comboBoxStates.SelectedValue);
                // Call SaveChanges method to update employee
                // into Entity Data Model
                if (entity.SaveChanges() > 0)
                    MessageBox.Show(
                        "Success to update employee");
                else
                {
                    MessageBox.Show("Failed to update employee or nothing changes!");
                }
            }
            else
            {
                // Initializes new employee and fill value to properties
                var employee = new Employee ()
                {
                    FirstName = textBoxFirstName.Text,
                    LastName = textBoxLastName.Text,
                    Address = textBoxAddress.Text,
                    DateOfBirth = DateOfBirth.SelectedDate,
                    Telephone = textBoxTelephone.Text,
                    Cellphone = textBoxCellphone.Text,
                    Email = textBoxEmail.Text,
                    StateCode = Convert.ToString(
                        comboBoxStates.SelectedValue)
                };
                // Call Add method to add new employee into Entity Data Model
                entity.Employees.Add(employee);
                // Call SaveChanges method to save new employee
                // to ERP database, success if return number greater than 0
                if (entity.SaveChanges() > 0)
                    MessageBox.Show (
                        "Success to add new employee");
                else
                {
                    MessageBox.Show("Failed to add new employee or duplicate data");
                }
            }
        }
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}
```

Instead of validating the required input for columns that are not allowed null in the database, you can specify the logical expression in CanExecuteSave method as follows.

### CanExecuteSave method – C# Code

```csharp
private void CanExecuteSave(object sender, CanExecuteRoutedEventArgs e)
{
    e.CanExecute = (textBoxFirstName.Text != ""
    && textBoxLastName.Text != ""
    && textBoxEmail.Text != ""
    && textBoxAddress.Text != ""
    && DateOfBirth.SelectedDate != null
    );
}
```

Notice that the ExecuteSave method is renamed from buttonSave_Click event handler, and then the same declarations for buttonDisplay button, the SaveData method called if Save command is added in the buttonSave button as follows.

### buttonSave button - XAML Code

```xml
<Button
    x:Name="buttonSave"
    Command="Save"
    Content="Save"
    HorizontalAlignment="Left"
    Margin="174,121,0,0"
    VerticalAlignment="Top"
    Width="90" Height="34"
/>
```

If the above steps are followed, run project and you will enter some information for new employee as the below output.

![](img/f685298421d5753c51fd9d68f58028f7_293_0.png)

Click Save button, it will call SaveData method which takes values from controls through Entity Data Model and save into Employees table in ERP database.

You will have received a dialog from above example if it's successfully inserted.

![](img/f685298421d5753c51fd9d68f58028f7_293_1.png)

By clicking OK button to close this dialog and continue click Display button after then, you have see an added employee as follows.

![](img/f685298421d5753c51fd9d68f58028f7_294_0.png)

## 3.3. Delete Button

In order to apply commanding for Delete action, you first redesign layout as shown in below picture.

![](img/f685298421d5753c51fd9d68f58028f7_294_1.png)

To add a ContextMenu control to ListView control, you just write XAML code right after ListView.View as shown below.

### ContextMenu and Command - XAML Code

```xml
...
</ListView.View>
<ListView.ContextMenu>
  <ContextMenu>
    <MenuItem Header="Edit"
      Command="Open"
      x:Name="MenuEdit"/>
    <MenuItem Header="Delete"
      Command="Delete"
      x:Name="MenuDelete"/>
  </ContextMenu>
</ListView.ContextMenu>
...
```

To embed a Button control in ListView control, you can use CellTemplate and DataTemplate as described in below example.

### Button and Command - XAML Code

```xml
<GridViewColumn Header="#" Width="65">
  <GridViewColumn.CellTemplate>
    <DataTemplate>
      <Button
        x:Name="DeleteButton"
        Command="Delete"
        Content="Delete"
        Width="50" Height="24"
        VerticalAlignment="Center"/>
    </DataTemplate>
```
