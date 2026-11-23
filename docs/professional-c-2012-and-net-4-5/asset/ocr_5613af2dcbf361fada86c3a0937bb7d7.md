```
}
private static void SaveFrameNavigationState(Frame frame)
{
    var frames = SessionStateForFrame(frame);
    frameState["Navigation"] = GetNavigationState();
}
```

For a restore of the data, the method RestoreAsync is available. This method opens a StorageFile and reads data using the DataContractSerializer:

```
public static async Task RestoreAsync()
{
    // Get the input stream for the SessionState file
    StorageFile file = await ApplicationData.Current.LocalFolder.GetFileAsync(
        sessionFileName);
    using (IInputStream inStream = await file.OpenSequentialReadAsync())
    {
        // Deserialize the Session State
        DataContractSerializer serializer = new DataContractSerializer(
            typeof(Dictionary<string, object>), _knownTypes);
        _sessionState = (Dictionary<string, object>)serializer.ReadObject(
            inStream.AsStreamForRead());
    }

    // Restore any registered frames to their saved state
    foreach (var weakFrameReference in _registeredFrames)
    {
        Frame frame;
        if (weakFrameReference.TryGetTarget(out frame))
        {
            frame.ClearValue(Frame.SessionStateProperty);
            RestoreFrameNavigationState(frame);
        }
    }
}
```

In the next section you'll add some code to make use of the SuspensionManager to save the navigation state.

# Navigation State

To save state on suspending of the application, the Suspending event of the App class is set the OnSuspending event handler. The event is fired when the application moves into suspended mode. With the argument SuspendingEventArgs, the SuspendingOperation can be accessed with the SuspendingOperation property. The GetDeferral property enables suspension of the application to be delayed, giving it some time to finish before it is suspended. GetDeferral returns a SuspendingDeferral that is used to inform the system that the application is not yet ready to be suspended. The amount of time that can be used is defined by the deadline property of SuspendingOperation. This property provides information about the time remaining before the application is suspended. After getting the SuspendingDeferral, the SaveAsync method of the SuspensionManager is invoked to save the application state:

```
private async void OnSuspending(object sender, SuspendingEventArgs e)
{
    var deferral = e.SuspendingOperation.GetDeferral();
    await SuspensionManager.SaveAsync();
    deferral.Complete();
}
```