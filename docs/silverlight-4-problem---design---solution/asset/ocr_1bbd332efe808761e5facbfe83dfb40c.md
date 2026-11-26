Now that the code behind is complete, you should be able to run the project and enter some of your current measurements into the measurement log page. Once you finish, you can come back to the dashboard and you should be presented with a MeasurementSummary control similar to the one shown in Figure 8-5.

# Adding Printing Support

Now that all the summary controls are complete and the dashboard is pretty much finished, it’s time to turn your attention to adding printing support for the various DataGrid controls on the food, exercise, and measurement log pages. It seems like a reasonable assumption that some users might be interested in printing a hard copy of their entries. Now, of course, those users always have the option of using the basic browser printing functionality. However, printing functionality does not always work out well for a Silverlight application. At best, it leaves the user with a full-blown screenshot of the application including the banner, navigation menu, data input controls and other elements, none of which are interesting to the user making the hard copy.

![](bbox=[0.61, 0.22, 0.93, 0.4])

FIGURE 8-5

As you probably know, one glaring omission from previous versions of Silverlight was interacting with the printer directly from code. Because of this limitation, it became difficult to nearly impossible for users to print reports or other areas of the screen of interest. Luckily, Microsoft heard users’ requests and added a great new feature to Silverlight 4 — Printer support.

To use this feature, you first need to add a new item to the right-click context menu on the food log page. The following code shows the updated XAML code for the context menu:

![](bbox=[0.09, 0.6, 0.13, 0.68])

```
```xml
<Canvas x:Name="RightClickMenu" Style="{StaticResource RightClickMenuStyle}" >
    <Border x:Name="RightClickBorder" Style="{StaticResource RightClickMenuBorderStyle}" >
        <StackPanel>
            <TextBlock x:Name="DeleteEntryMenu"
                Text="Delete Selected Entries" Style="{StaticResource
                RightClickMenuItemStyle}" />
            <TextBlock x:Name="PrintMenuItem" Text="Print Entries"
                Style="{StaticResource RightClickMenuItemStyle}" />
            <TextBlock x:Name="CancelMenuItem" Text="Cancel"
                Style="{StaticResource RightClickMenuItemStyle}" />
        </StackPanel>
    </Border>
</Canvas>
```
```