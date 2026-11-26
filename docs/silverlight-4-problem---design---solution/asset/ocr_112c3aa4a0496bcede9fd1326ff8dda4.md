```
Value="Activity" />
</ria_data:FilterDescriptorCollection>
<ria_controls:DomainDataSource.FilterDescriptors>
</ria_controls:DomainDataSource>
```

# Code snippet ExerciseLog.xaml

As you can see, each filter is set up to ensure that only the entries for the correct exercise type will appear in the DataGrid control. The beauty of this solution is that because you are sharing a DomainContext between all three of the controls, you don’t have to worry about coordinating update and delete operations once you implement those features.

All the remaining elements of the user interface are basically the same as they were for the food log page. The DataGrid controls will still be using the CheckBox column so that users can select multiple rows when deleting entries. You will also still have a CheckBox control in the header of the delete column that will performing the Select/Deselect All logic as well. As far as the “Delete selected entries” Button control, when you get to the code behind everything should work the same way with the exception that instead of looking for selected items in one DataGrid, you will need to check all of the DataGrid controls before the call to SubmitChanges occurs.

Once all of the required controls are added to the user interface, you are left with the data entry screen shown in Figure 6-2.

![](bbox=[0.106, 0.492, 0.888, 0.92])