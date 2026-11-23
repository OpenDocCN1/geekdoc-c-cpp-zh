The code for the extender provider is shown here:

```
[ProvideProperty("Weekday", typeof(SequenceActivity))]
public class WeekdayExtenderProvider : IExtenderProvider
{
    bool IExtenderProvider.CanExtend(object extendee)
    {
        bool canExtend = false;

        if ((this != extendee) && (extendee is SequenceActivity))
        {
            Activity parent = (Activity)extendee.Parent;

            if (null != parent)
                canExtend = parent is DaysOfWeekActivity;
        }

        return canExtend;
    }

    public WeekdayEnum GetWeekday(Activity activity)
    {
        WeekdayEnum weekday = WeekdayEnum.None;

        Activity parent = activity.Parent;

        if ((null != parent) && (parent is DaysOfWeekActivity))
            weekday = (WeekdayEnum)DaysOfWeekActivity.GetWeekday(activity);

        return weekday;
    }

    public void SetWeekday(Activity activity, WeekdayEnum weekday)
    {
        Activity parent = activity.Parent;

        if ((null != parent) && (parent is DaysOfWeekActivity))
            DaysOfWeekActivity.SetWeekday(activity, weekday);
    }
}
```

An extender provider is attributed with the properties that it provides, and for each of these properties it must provide a public Get<Property> and set<Property> method. The names of these methods must match the name of the property with the appropriate Get or Set prefix.

With the preceding changes made to a Designer and the addition of the extender provider, when you add a sequence activity within the Designer (shown here as sequenceActivity1), you will see the properties in Figure 57-14 within Visual Studio.

Extender providers are used for other features in .NET. One common one is to add tooltips to controls in a Windows Forms project — this registers an extender and adds a ToolTip property to each control on the form.

![](bbox=[0.66, 0.68, 0.89, 0.81])

# WORKFLOWS

Up to this point, the chapter has concentrated on activities but has not discussed workflows. A workflow is simply a list of activities, and indeed a workflow itself is just another type of activity. Using this model simplifies the runtime engine, because the engine just needs to know how to execute one type of object — that being anything derived from the Activity class.