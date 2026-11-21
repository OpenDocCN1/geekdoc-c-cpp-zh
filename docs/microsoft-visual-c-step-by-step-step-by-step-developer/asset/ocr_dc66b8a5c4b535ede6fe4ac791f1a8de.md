The ProgressRing control displays the rotating ring of activity that you may have seen when an application is busy. This control indicates to the user that there is activity—in other words, the application hasn’t frozen. The control is only active when the IsBusy property of the ViewModel is true. Setting the Canvas.ZIndex property to 1 ensures that the progress ring appears in front of all other controls on the page when it’s active.

+   7. Add the TextBlock control shown next to the end of the customersTabularView Grid control, after the control that displays the customer's phone number. This control will display the message held in the LastError property of the ViewModel.

```
...
<Grid x:Name="customersTabularView" Margin="40,54,0,0" Visibility="Visible">
    ...
    <Grid Grid.Row="2">
        <TextBlock Grid.Row="5" Grid.Column="3" Grid.ColumnSpan="3" x:Name="phone" .../>
        <TextBlock Grid.Row="6" Grid.Column="3" Grid.ColumnSpan="7"
            Style="{StaticResource ErrorMessageStyle}" Text="{Binding LastError}"/>
    </Grid>
</Grid>
...
```

+   8. Find the customersColumnarView Grid control. Add a sixth RowDefinition control to the Grid control nested inside the customersColumnarView Grid control as follows:

```
...
<Grid x:Name="customersColumnarView" Margin="10,20,10,20" Visibility="Collapsed">
    ...
    <Grid Grid.Row="1">
        ...
        <Grid.RowDefinitions>
            <RowDefinition/>
            <RowDefinition/>
            <RowDefinition/>
            <RowDefinition/>
            <RowDefinition/>
            <RowDefinition/>
        </Grid.RowDefinitions>
    </Grid>
...
```

+   9. At the end of the nested Grid control, add a TextBlock control that displays the message in the LastError property of the ViewModel class:

```
...
<TextBox Grid.Row="5" Grid.Column="1" x:Name="cPhone" .../>
<TextBlock Grid.Row="6" Grid.Column="0" Grid.ColumnSpan="2"
    Style="{StaticResource ErrorMessageStyle}" Text="{Binding LastError}"/>
</Grid>
```