# Configuring the Tracking Participant

Before using the DNRequestTrackingParticipant extension, you must configure it, and also add it to the workflow instance that is assumed to use it. The following extract from MainWindow.xaml.cs shows how you can do this:

```
```csharp
public partial class MainWindow
{
    // ...

    private DNRequestTrackingParticipant _TrackingParticipant;

    private void Window_Loaded(object sender, RoutedEventArgs e)
    {
        // ...

        InitTrackingParticipant();
        // ...
    }

    private void InitTrackingParticipant()
    {
        var profile =
            new TrackingProfile
            {
                Name = "DNRequestTrackingProfile",
                Queries =
                {
                    new WorkflowInstanceQuery (States = { "*" } ),
                    new BookmarkResumptionQuery ( Name = "*" ),
                    new ActivityStateQuery
                    {
                        ActivityName = "*",
                        States = { "*" }
                    },
                    new CustomTrackingQuery
                    {
                        Name = "*",
                        ActivityName = "*"
                    }
                },
            };

        _TrackingParticipant =
            new DNRequestTrackingParticipant ( TrackingProfile = profile );
    }

    private void ConfigureWorkflow(WorkflowApplication wf)
    {
        wf.InstanceStore = InstanceStore;
        wf.PersistableIdle = e => PersistableIdleAction.Unload;
        wf.Extensions.Add(_TrackingParticipant);
    }
}
```
```

When the application's main window is loaded, the InitTrackingParticipant method creates a TrackingProfile and passes it to the newly created DNRequestTrackingParticipant