```
}
}
```

Secondly, add GroupStyle property into ListView under XAML code as follows.

# GroupStyle property - XAML Code

```
<ListView.GroupStyle>
<GroupStyle>
<GroupStyle.ContainerStyle>
<Style TargetType="{x:Type GroupItem}">
<Setter Property="Template">
<Setter.Value>
<ControlTemplate>
<Expander IsExpanded="True">
<Expander.Header>
<StackPanel
Orientation="Horizontal">
<TextBlock
Text="{Binding Name}"/>
<TextBlock Text=": "/>
<TextBlock
Text="{Binding ItemCount}" />
<TextBlock
Text=" employee(s) " />
</StackPanel>
</Expander.Header>
<ItemsPresenter />
</Expander>
</ControlTemplate>
</Setter.Value>
</Setter>
</Style>
</GroupStyle>
</ListView.GroupStyle>
```