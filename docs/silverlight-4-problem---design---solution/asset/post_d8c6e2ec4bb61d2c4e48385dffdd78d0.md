
```xml
ControlName="Calendar" PropertyName="SelectedDate"
RefreshEventName="SelectedDatesChanged" />
</ria_controls:DomainDataSource.QueryParameters>
</ria_controls:DomainDataSource>
```

## Code snippet ExerciseLog.xaml

Ordinarily I would hold off on discussing code behind logic until the coverage for that section. However, I am making an exception in this case because I want you to completely understand how to get the DomainDataSource control working correctly in this particular scenario. Although the DomainDataSource control allows you to specify generic Parameter objects in the XAML, you can’t really do that for the user_id parameter here. The user_id is available only from the static Globals class and because it’s static, you won’t be able to declare an instance of it in the UserControl.Resources section. It’s not really a big deal, however, as you can just as easily add the parameter to the QueryParameters collection in the code behind, as shown here:

![](img/48bd489c833bd759ce4dd6ba5f9656fe_273_0.png)

```csharp
public partial class ExerciseLog: Page
{
    private ExerciseContext context = new ExerciseContext();

    public ExerciseLog()
    {
        InitializeComponent();

        Loaded += (s, e) =>
        {
            // Extract a copy of the shared
            // DomainContext from the Page.Resources
            context = this.Resources["ExerciseContext"] as ExerciseContext;

            Parameter user_id = new Parameter();
            user_id.ParameterName = "user_id";
            user_id.Value = Globals.CurrentUserId;

            // Ensure that the user_id parameter is set for all
            // DomainDataSource controls before the query is executed
            CardioData.QueryParameters.Add(user_id);
            WeightTrainingData.QueryParameters.Add(user_id);
            ActivityData.QueryParameters.Add(user_id);
        };
    }
}
```

## Code snippet ExerciseLog.xaml.cs

Once you add the new Parameter to the collection in the constructor, the call to GetExerciseLogEntries will succeed and all three DataGrid controls will be loaded, although at this point they will all contain the same exact data, just different column definitions. This, of course, is where the filtering feature of the DomainDataSource control comes in handy. Configuring the filtering feature is as simple as adding FilterDescriptor declarations to the FilterDescriptorsCollection of the DomainDataSource control. In most cases, you simply need to set the PropertyPath attribute to the property being filtered, set the Value attribute to the value to compare against, and finally set the Operator attribute to the one of the various comparison operators that is available. The FilterDescriptor supports several comparison operators including Contains, IsEqualTo, and IsGreaterThanOrEqualTo. The following code shows how each of the DomainDataSource controls has been configured for filtering on the exercise log page:

![](img/48bd489c833bd759ce4dd6ba5f9656fe_274_0.png)

```xml
<ria_controls:DomainDataSource x:Name="CardioData"
    QueryName="GetExerciseLogEntries" AutoLoad="True"
    DomainContext="{StaticResource ExerciseContext}">
    <ria_controls:DomainDataSource.QueryParameters>
        <ria_controls:ControlParameter ParameterName="entry_date"
            ControlName="Calendar" PropertyName="SelectedDate"
            RefreshEventName="SelectedDatesChanged" />
    </ria_controls:DomainDataSource.QueryParameters>
    <ria_controls:DomainDataSource.FilterDescriptors>
        <ria_data:FilterDescriptorCollection>
            <ria_data:FilterDescriptor
                PropertyPath="Exercise.ExerciseType.type_name" Operator="IsEqualTo"
                Value="Cardio" />
        </ria_data:FilterDescriptorCollection>
    </ria_controls:DomainDataSource.FilterDescriptors>
</ria_controls:DomainDataSource>

<ria_controls:DomainDataSource x:Name="WeightTrainingData"
    QueryName="GetExerciseLogEntries" AutoLoad="True"
    DomainContext="{StaticResource ExerciseContext}">
    <ria_controls:DomainDataSource.QueryParameters>
        <ria_controls:ControlParameter ParameterName="entry_date"
            ControlName="Calendar" PropertyName="SelectedDate"
            RefreshEventName="SelectedDatesChanged" />
    </ria_controls:DomainDataSource.QueryParameters>
    <ria_controls:DomainDataSource.FilterDescriptors>
        <ria_data:FilterDescriptorCollection>
            <ria_data:FilterDescriptor
                PropertyPath="Exercise.ExerciseType.type_name" Operator="IsEqualTo"
                Value="Weight Training" />
        </ria_data:FilterDescriptorCollection>
    </ria_controls:DomainDataSource.FilterDescriptors>
</ria_controls:DomainDataSource>

<ria_controls:DomainDataSource x:Name="ActivityData"
    QueryName="GetExerciseLogEntries" AutoLoad="True"
    DomainContext="{StaticResource ExerciseContext}">
    <ria_controls:DomainDataSource.QueryParameters>
        <ria_controls:ControlParameter ParameterName="entry_date"
            ControlName="Calendar" PropertyName="SelectedDate"
            RefreshEventName="SelectedDatesChanged" />
    </ria_controls:DomainDataSource.QueryParameters>
    <ria_controls:DomainDataSource.FilterDescriptors>
        <ria_data:FilterDescriptorCollection>
            <ria_data:FilterDescriptor
                PropertyPath="Exercise.ExerciseType.type_name" Operator="IsEqualTo"
                Value="Activity" />
        </ria_data:FilterDescriptorCollection>
    </ria_controls:DomainDataSource.FilterDescriptors>
</ria_controls:DomainDataSource>
```

## Code snippet ExerciseLog.xaml

As you can see, each filter is set up to ensure that only the entries for the correct exercise type will appear in the DataGrid control. The beauty of this solution is that because you are sharing a DomainContext between all three of the controls, you don’t have to worry about coordinating update and delete operations once you implement those features.

All the remaining elements of the user interface are basically the same as they were for the food log page. The DataGrid controls will still be using the CheckBox column so that users can select multiple rows when deleting entries. You will also still have a CheckBox control in the header of the delete column that will perform the Select/Deselect All logic as well. As far as the “Delete selected entries” Button control, when you get to the code behind everything should work the same way with the exception that instead of looking for selected items in one DataGrid, you will need to check all of the DataGrid controls before the call to SubmitChanges occurs.

Once all of the required controls are added to the user interface, you are left with the data entry screen shown in Figure 6-2.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_275_0.png)

## Database

The database design calls for the creation of the following new tables:
exercise_types, muscle_groups, exercises, exercises_muscle_groups, and finally exercise_logs.
The exercise_types table should be pre-populated with the available exercise types, as shown in
Table 6-7.

| ID | TYPE_NAME | DESCRIPTION |
|---|---|---|
| 1 | Cardio | Cardio Exercises |
| 2 | Weight Training | Weight Training Exercises |
| 3 | Activities | Additional Activities |

In addition to populating the exercise_types table, you also need to provide a default list of supported
muscle groups. You won't be allowing users to add to this list so it should be populated manually
and left alone. As you will see in the “Business Logic” section, you won't even expose methods for
updating, inserting, or deleting from this or the exercise_types tables. These tables are basically being
used to store constant values for exercise types and muscle groups. Table 6-8 shows how the muscle_groups table should be created.

| ID | GROUP_NAME |
|---|---|
| 1 | Neck |
| 2 | Shoulders |
| 3 | Chest |
| 4 | Arms |
| 5 | Abs |
| 6 | Legs |
| 7 | Back |

Finally, because users will expect to select from a list of existing exercises, you also need to populate
the exercises table. All you have to do is add a couple of hundred exercises to the table and that
should be sufficient. Did that get your attention? Don't worry — I have already done that work and
included some sample exercises in the exercises table of the supplied MDF file for this chapter. I
