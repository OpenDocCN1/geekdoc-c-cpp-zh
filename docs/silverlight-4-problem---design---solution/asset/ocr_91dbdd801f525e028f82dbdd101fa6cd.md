```
<fitnesstrackerplus_calendar:ValidLogDateSelector.
ValidDateStyle>
    <Style BasedOn="{StaticResource
    BasicDayButtonStyle}" TargetType="toolkit_primitives:GlobalCalendarDayButton">
        <Setter Property="Background"
        Value="#FF999999" />
    </Style>
</fitnesstrackerplus_calendar:ValidLogDateSelector.
InvalidLogDateStyle>
    <Style BasedOn="{StaticResource
    BasicDayButtonStyle}" TargetType="toolkit_primitives:GlobalCalendarDayButton">
        <Setter Property="Background"
        Value="#FFFFFFF" />
    </Style>
</fitnesstrackerplus_calendar:ValidLogDateSelector.
InvalidLogDateStyle>
    </fitnesstrackerplus_calendar:ValidLogDateSelector>
    <toolkit:GlobalCalendarDayButtonStyleSelector>
</toolkit:GlobalCalendar>
```

Code snippet FoodLog.xaml

There is something in the preceding code that I want to bring to your attention. Notice how the styles defined in the ValidLogDateStyle and InvalidLogDateStyle are based on the BasicDayButtonStyle. The BasicDayButtonStyle is part of the GlobalCalendar and requires the following namespace declaration in App.xaml.

![](bbox=[0.03, 0.56, 0.09, 0.62])

```
xmlns:toolkit_primitives="clr-
namespace:System.Windows.Controls.Primitives;
assembly=System.Windows.Controls.Toolkit"
```

Code snippet App.xaml

You also need to include the complete BasicDayButtonStyle definition in the App.xaml file in order for the BasedOn property to work correctly. I won't list that particular style because it is massive, but if you take a look at App.xaml you will find the complete declaration there. So now that you have a couple of styles designed, how does the GlobalCalendar actually make use of them? Well the GlobalCalendar is looking for a custom implementation of the CalendarDayButtonStyleSelector. In this case, that implementation is the ValidLogDateSelector class.

You should create a new folder in the Silverlight project called Utility and add the new class to the project. Now typically this discussion could be held off until the business logic discussion, but I want to show you how this works while the XAML code is still fresh in your mind. After you add the class, the GlobalCalendar will call the SelectStyle method passing in the current day and the button container object. While in this method you can check the date against a list of valid food log dates to see if there