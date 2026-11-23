```
Binding="{Binding Telephone, Mode=OneWay}" />
</DataGrid.Columns>
</DataGrid>
```

This section is also designed to use Entity Data Model and LINQ syntax by using familiar snippet code in previous project.

Here is something familiar you will have received from above example.

![](bbox=[0.172, 0.292, 0.875, 0.605])

If you need to illustrate how the groups as follows. You can use setting the GroupStyle to something like the following XAML snippet.

# GroupStyle - XAML Code

```
<DataGrid.GroupStyle>
    <GroupStyle>
        <GroupStyle.ContainerStyle>
            <Style TargetType="{x:Type GroupItem}">
                <Setter Property="Control.Template">
                    <Setter.Value>
                        <ControlTemplate
```