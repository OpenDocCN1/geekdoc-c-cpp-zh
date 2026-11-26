In the previous code, the actual delete operation is accomplished by simply removing the selected entry from the ExerciseLogEntries EntityList object of the ExerciseContext object.

# Accessing Previous Entries

The final aspect of the code behind to be aware of is the GlobalCalendar. Earlier, you saw how to make the GlobalCalendar work as a ControlParameter to each of the DomainDataSource controls. This means that as the user selects various dates on the calendar, the DomainDataSource controls will automatically refresh and load the exercise log entries associated with the selected date. However, you still need to make sure that the Globals.SelectedDate is updated during this event as well so that if the user changes to the food or measurement log pages the correct entries will be loaded when those pages are displayed. The logic for this is the same as in the previous chapter — just add an event handler for the SelectedDatesChanged event on the GlobalCalendar control and set the Globals.SelectedDate property to the date selected.

![](bbox=[0.03, 0.35, 0.08, 0.42])

```
Calendar.SelectedDatesChanged += (se, ev) =>
{
    if (Calendar.SelectedDate.HasValue)
        Globals.SelectedDate = Calendar.SelectedDate.Value;
};
```

Code snippet ExerciseLog.xaml.cs

# SUMMARY

We have come to the conclusion of yet another chapter. You now have two-thirds of the data entry work complete in the form of fully functional food and exercise log pages. Users can select from default foods and exercises or even create their own custom entries. You have also seen how to make use of new powerful new controls such as the DomainDataSource, TimePicker, GlobalCalendar, and DataForm to name a few. You have also been introduced to several control events that, when implemented, can give you access to controls that have been defined in DataTemplate declarations and would normally be difficult to gain access to. An alternate way of displaying the ProgressBar control was proposed in this chapter and should give you the basis for creative ways to make use of the new element-to-element binding feature of Silverlight. Knowing that you can now bind properties such as a control’s Visibility to values from their controls can make for some powerful user interface enhancements. Perhaps most importantly, by creating the cascading ComboBox controls, you have provided users with the most efficient way to perform data entry in exercise log entries.

Now it’s time to move on to the final piece of the data entry puzzle — the measurement log page. By creating this page, you will be giving users the ability to record various measurements as well as images of themselves so that they can easily see if they are achieving their desired results. The next chapter covers not only more Silverlight data entry techniques but also how to provide users with the ability to upload and store images from the Silverlight client.