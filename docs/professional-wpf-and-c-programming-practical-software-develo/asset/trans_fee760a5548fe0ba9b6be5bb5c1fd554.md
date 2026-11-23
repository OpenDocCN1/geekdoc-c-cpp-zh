

![](img/f685298421d5753c51fd9d68f58028f7_286_0.png)

在本节中，我将重新展示保存、新建（关联 New 命令）、删除、编辑（关联 Open 命令）、显示（关联 Find 命令）、打印和关闭按钮的 Click 事件，如下表所示。

| 属性 | 按钮 | 描述 |
| :--- | :--- | :--- |
| 关闭 | 关闭 | 获取表示关闭命令的值。 |
| 删除 | 删除 | 获取表示删除命令的值。 |
| 查找 | 显示 | 获取表示查找命令的值。 |
| 新建 | 新建 | 获取表示新建命令的值。 |
| 打开 | 编辑 | 获取表示打开命令的值。 |
| 保存 | 保存 | 获取表示保存命令的值。 |
| 自定义 | 导出 | 获取表示导出命令的值。 |

现在，让我们执行以下步骤，为显示、保存和删除按钮实现 CommandBinding。

## 3.1. 显示按钮

首先，您将使用 CommandBinding 为命令创建绑定，就像为应用程序命令创建绑定一样，以下示例显示查找命令。

### CommandBinding - XAML 代码

```xml
<Window.CommandBindings>
    <CommandBinding
        Command="ApplicationCommands.Find"
        Executed="ExecuteFind"
        CanExecute="CanExecuteFind"/>
</Window.CommandBindings>
```

其次，您可以按如下方式实现 ExecuteFind 方法。

### ExecuteFind 方法 – C# 代码

```csharp
private void ExecuteFind(object sender, ExecutedRoutedEventArgs e)
{
    // Call DisplayData method to find match records and display on control
    DisplayData();
}
```

以下是 CanExecuteFind 方法的示例。

### CanExecuteFind 方法 – C# 代码

```csharp
private void CanExecuteFind(object sender, CanExecuteRoutedEventArgs e)
{
    e.CanExecute = true;
}
```

如前所述，当前项目是从可用项目复制而来，您只需将 buttonDisplay_Click 事件处理程序方法重命名为 DisplayData 方法，并在 ExecuteFind 方法中调用该方法即可。

在这种情况下，现在 buttonDisplay_Click 事件处理程序方法是 DisplayData 方法，如下所示。

### DisplayData 方法 – C# 代码

```csharp
private void DisplayData ()
{
    // Initializes the Entity Data Model name ERP EF
    ERPEF entity = new ERPEF ();
    // Assign list of employees to listview control by ItemsSource property
    listViewData.ItemsSource = entity.Employees.ToList ();
}
```

修改一些代码片段非常简单，完成后，您只需在 XAML 代码中将 Click 事件替换为 Command，即可使用自己的命令。

以下是在 buttonDisplay 按钮上使用命令的示例。

### buttonDisplay - XAML 代码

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

最后，定义上述示例并在 Visual Studio 中运行程序后，您将看到以下屏幕截图。

![](img/f685298421d5753c51fd9d68f58028f7_289_0.png)

## 3.2. 保存按钮

与往常一样，我为 buttonDisplay 定义了 Commanding。您可以按如下方式在 CommandBindings 中为 buttonSave 定义 CommandBinding。

### 示例 1：XAML 代码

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

接下来，您必须实现 ExecuteSave 和 CanExecuteSave 方法，但请记住在 ExecuteSave 方法中调用 SaveData 方法，如下所示。

### ExecuteSave 方法 – C# 代码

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

与其验证数据库中不允许为空的列的必填输入，不如在 CanExecuteSave 方法中指定逻辑表达式，如下所示。

### CanExecuteSave 方法 – C# 代码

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

请注意，ExecuteSave 方法是从 buttonSave_Click 事件处理程序重命名而来，然后与 buttonDisplay 按钮的相同声明一样，如果在 buttonSave 按钮中添加了保存命令，则会调用 SaveData 方法，如下所示。

### buttonSave 按钮 - XAML 代码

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

如果按照上述步骤操作，运行项目后，您将为新员工输入一些信息，如下输出所示。

![](img/f685298421d5753c51fd9d68f58028f7_293_0.png)

单击保存按钮，将调用 SaveData 方法，该方法通过实体数据模型从控件获取值并保存到 ERP 数据库的 Employees 表中。

如果上述示例成功插入，您将收到一个对话框。

![](img/f685298421d5753c51fd9d68f58028f7_293_1.png)

单击确定按钮关闭此对话框，然后继续单击显示按钮，您将看到已添加的员工，如下所示。

![](img/f685298421d5753c51fd9d68f58028f7_294_0.png)

## 3.3. 删除按钮

为了为删除操作应用命令，您首先需要重新设计布局，如下图所示。

![](img/f685298421d5753c51fd9d68f58028f7_294_1.png)

要向 ListView 控件添加 ContextMenu 控件，只需在 ListView.View 之后编写如下所示的 XAML 代码即可。

### ContextMenu 和命令 - XAML 代码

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

要在 ListView 控件中嵌入 Button 控件，可以使用如下示例中所述的 CellTemplate 和 DataTemplate。

### 按钮和命令 - XAML 代码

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

