Here is example shows how to add DataGridCheckBoxColumn to DataGrid control.

# DataGridCheckBoxColumn - XAML Code

```
<DataGridCheckBoxColumn
    Width="30" Header="#"
    Binding="{Binding IsActivated, Mode=TwoWay}"
/>
```

Here is example shows how to add DataGridComboBoxColumn to DataGrid control.

# DataGridComboBoxColumn - XAML Code

```
<DataGridComboBoxColumn
    x:Name="ComboBoxState"
    Header="State" Width="80"
    DisplayMemberPath="StateName"
    SelectedValuePath="StateCode"
    SelectedValueBinding=
    "{Binding StateCode, Mode=TwoWay}"
/>
```

If the above steps are followed, you will get the below picture in Visual Studio.