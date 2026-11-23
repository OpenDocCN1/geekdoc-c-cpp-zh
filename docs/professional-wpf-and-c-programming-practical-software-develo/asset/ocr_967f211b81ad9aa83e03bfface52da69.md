# Data Binding - XAML Code

```
<ListView
    x:Name="listView" Height="100" Margin="10,0,9,0">
<ListView.View>
    <GridView>
        <GridViewColumn Header="Qualification" Width="80"
            DisplayMemberBinding="{Binding Qualification}"/>
        <GridViewColumn Header="Major" Width="80"
            DisplayMemberBinding="{Binding Major}"/>
        <GridViewColumn Header="University" Width="180"
            DisplayMemberBinding="{Binding University}"/>
        <GridViewColumn Header="Yr. Attended" Width="75"
            DisplayMemberBinding="{Binding YearAttended}"/>
        <GridViewColumn Header="Country" Width="80"
            DisplayMemberBinding="{Binding Country}"/>
        <GridViewColumn Header="Grade" Width="70"
            DisplayMemberBinding="{Binding Grade}"/>
    </GridView>
</ListView.View>
</ListView>
```