+   - New ways to monitor activities

+   - UpDownCounter metric

And to demonstrate these improvements, we will create a new console application project and call it **ObservabilityImprovements**. It can either be created from a GUI of an IDE or by executing the following command:

```
dotnet new console -o ObservabilityImprovements
```

Now, we will start adding content to it too. First, we will have a look at the new ways we can monitor activities.

# ## New ways to monitor activity

**System.Diagnostics.Activity** is a class that represents a running process from the context of logging. Its main purpose is to obtain the status and some other supporting information about the running processes and log it.

To have a look at what activity monitoring options are available in .NET 7, we will add the **ActivityMonitoring.cs** file to the **ObservabilityImprovements** project with the following content:

```
using System.Diagnostics;
```

```
namespace ObservabilityImprovements;
```

```
public static class ActivityMonitoring
{
}
```

Now, we will start adding various methods to it to showcase new activity monitoring features. We will start by adding the logic that monitors a stopped activity.

# ## Monitoring stopped activities

To monitor stopped activities, an **IsStopped** property has been added to the **Activity** class. And to demonstrate its usage, we can add the following method to our newly created class:

```
public static void MonitorStoppedActivity()
{
    var activity = new Activity("test");
    activity.Start();
    activity.Stop();
}
```