![](bbox=[0.28, 0.11, 0.72, 0.31])

# 6. Bubbling Routed Events in DataGrid Control

Following the project name WpfAppEditByGridView in Chapter 6, it is described the how to edit and update directly an employee by using some methods of DataGrid control.

Now, copy project name is WpfAppRoutedEventGridView then add to button controls by using DataGridTemplateColumn as follows.

```
Button control - XAML Code

<DataGridTemplateColumn Width="50*">
<DataGridTemplateColumn.CellTemplate>
<DataTemplate >
<Button >Delete</Button>
</DataTemplate>
</DataGridTemplateColumn.CellTemplate>
</DataGridTemplateColumn>
<DataGridTemplateColumn>
<DataGridTemplateColumn Width="60*">
<DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<Button>Notify</Button>
</DataTemplate>
</DataGridTemplateColumn.CellTemplate>
</DataGridTemplateColumn>
```