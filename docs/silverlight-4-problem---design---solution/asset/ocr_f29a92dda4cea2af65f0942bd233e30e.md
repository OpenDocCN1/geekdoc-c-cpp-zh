The main feature being implemented in this chapter is the exercise log page. Users will visit this page to enter any exercises performed on a given day. The design of this page calls for the primary data entry tasks to be performed through the use of ComboBox controls. Users will be expected to utilize the ComboBox controls to find a matching exercise. After a selection is made, a new entry is added to the log. As was the case with the food log page, if users cannot find an accurate matching exercise they always have the option of creating a custom exercise and adding that custom exercise to their log. Like the food log page, users will be expected to quickly add all of the exercises performed and then go back to the entries to make updates to any additional information that is related to those exercises. The solution, as always, is broken down into discussions centering on the user interface, database, data access, business logic, and finally the user interface code behind page.

# User Interface

The user interface for this page will begin with the same DockPanel container structure that was used when creating the food log page. This structure keeps the data entry controls toward the top of the page with the GlobalCalendar docked at the top right of the page. All the DataGrid controls will reside at the end of the DockPanel declaration and make use of the LastChildFill property on the DockPanel to ensure that the DataGrid area utilizes all of the available screen space. Once again, by making use of the DockPanel along with the LastChildFill property you will ensure that the DataGrid area will stretch to fill all the remaining screen real estate, even if the browser window is resized. The best part is that no complicated JavaScript code is required to get this working.

# Control Layout

The following code shows the DockPanel container structure and overall layout of the exercise log page user interface:

![](bbox=[0.03, 0.57, 0.08, 0.63])

```
```xml
<Style x:Key="LogDockPanelStyle" TargetType="toolkit:DockPanel">
    <Setter Property="LastChildFill" Value="True" />
</Style>

<toolkit:DockPanel Style="{StaticResource LogDockPanelStyle}">
    <toolkit:DockPanel Style="{StaticResource HeaderDockPanelStyle}">
        <TextBlock Style="{StaticResource ExerciseLogHeader}" />
        <TextBlock x:Name="SelectedDate" Style="{StaticResource SelectedDateTextStyle}" />
    </toolkit:DockPanel>
    <ProgressBar x:Name="ProgressBar" Style="{StaticResource ProgressBarStyle}" />
    <toolkit:DockPanel>
        <StackPanel Style="{StaticResource CalendarPanelStyle}">
            <toolkit:GlobalCalendar ... />
        </StackPanel>
        <StackPanel Style="{StaticResource LogPanelStyle}">
        </StackPanel>
    </toolkit:DockPanel>
</toolkit:DockPanel>
```
```