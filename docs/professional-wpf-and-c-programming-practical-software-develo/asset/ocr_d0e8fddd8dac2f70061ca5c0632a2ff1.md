```
</DataTemplate>
</DataGrid.RowDetailsTemplate>
```

You should be aware that the detail panel is displayed any type or data that Entity Data Model contains. Here is example to illustrate how to bind the Photo or Picture into the Image control.

# RowDetailsTemplate - XAML Code

```
<DataGrid.RowDetailsTemplate>
    <DataTemplate>
        <Image Height="50"
           Source="{Binding Photo}" />
    </DataTemplate>
</DataGrid.RowDetailsTemplate>
```

As the above example, the data template gets the object that is bound to this row passed by the DataContext and can bind to it. Here is a picture shows detail panel once you select item.

![](bbox=[0.16, 0.54, 0.87, 0.76])

# 3.2.Master and Details

Following the previous project, you need to add the new table name FamilyRelations and update the Entity Data Model diagram as follows.