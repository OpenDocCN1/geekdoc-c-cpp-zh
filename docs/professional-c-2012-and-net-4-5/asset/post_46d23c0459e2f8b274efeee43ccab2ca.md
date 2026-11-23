
The sample application to demonstrate the life cycle of Windows 8 apps (LifecycleSample) is started with the Blank App template. After creation of the project, a new Basic Page named MainPage is added to replace the originally created MainPage from the project. The Visual Studio item template Basic Page adds several files to the Common directory. One of these files is SuspensionManager.cs, which contains the class SuspensionManager. This class greatly assists with state management.

To demonstrate navigation state, the application contains the basic pages Page1 and Page2 in addition to the MainPage. Each of these pages contains a button for navigation. The button of the MainPage has a Click event handler that navigates to Page2, as shown in the following code snippet (file MainPage.xaml.cs):

```csharp
private void OnGotoPage2(object sender, RoutedEventArgs e)
{
    Frame.Navigate(typeof(Page2));
}
```

The other handlers are similar. The goal is to enable users to return to the page they had open in case the application was terminated in between.

## Suspension Manager

The SuspensionManager class (code file LifecycleSample/Common/SuspensionManager.cs) contains a SaveAsync method that saves both frame navigation state and session state. For navigation state, the method sets it with all registered frames in the method SaveFrameNavigationState. In the following example, the frame state is added to the session state to save them together. Session state first is written to a MemoryStream with the help of the DataContractSerializer, and afterward is written to the XML file _sessionState.xml:

```csharp
private static Dictionary<string, object> _sessionState =
    new Dictionary<string, object>();
private static List<Type> _knownTypes = new List<Type>();
private const string sessionStateFilename = "._sessionState.xml";

public static async Task SaveAsync()
{
    // Save the navigation state for all registered frames
    foreach (var weakFrameReference in _registeredFrames)
    {
        Frame frame;
        if (weakFrameReference.TryGetTarget(out frame))
        {
            SaveFrameNavigationState(frame);
        }
    }

    // Serialize the session state synchronously to avoid asynchronous access
    // to shared state
    MemoryStream sessionData = new MemoryStream();
    DataContractSerializer serializer =
        new DataContractSerializer(typeof(Dictionary<string, object>), _knownTypes);
    serializer.WriteObject(sessionData, _sessionState);

    // Get an output stream for the SessionState file and write the
    // state asynchronously
    StorageFile file = await ApplicationData.Current.LocalFolder.CreateFileAsync(
        sessionStateFilename, CreationCollisionOption.ReplaceExisting);
    using (Stream fileStream = await file.OpenStreamForWriteAsync())
    {
        sessionData.Seek(0, SeekOrigin.Begin);
        await sessionData.CopyToAsync(fileStream);
        await fileStream.FlushAsync();
    }
}
private static void SaveFrameNavigationState(Frame frame)
{
    var frames = SessionStateForFrame(frame);
    frameState["Navigation"] = GetNavigationState();
}
```

For a restore of the data, the method RestoreAsync is available. This method opens a StorageFile and reads data using the DataContractSerializer:

```csharp
public static async Task RestoreAsync()
{
    // Get the input stream for the SessionState file
    StorageFile file = await ApplicationData.Current.LocalFolder.GetFileAsync(
        sessionStateFilename);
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

## Navigation State

To save state on suspending of the application, the Suspending event of the App class is set the OnSuspending event handler. The event is fired when the application moves into suspended mode. With the argument SuspendingEventArgs, the SuspendingOperation can be accessed with the SuspendingOperation property. The GetDeferral property enables suspension of the application to be delayed, giving it some time to finish before it is suspended. GetDeferral returns a SuspendingDeferral that is used to inform the system that the application is not yet ready to be suspended. The amount of time that can be used is defined by the deadline property of SuspendingOperation. This property provides information about the time remaining before the application is suspended. After getting the SuspendingDeferral, the SaveAsync method of the SuspensionManager is invoked to save the application state:

```csharp
private async void OnSuspending(object sender, SuspendingEventArgs e)
{
    var deferral = e.SuspendingOperation.GetDeferral();
    await SuspensionManager.SaveAsync();
    deferral.Complete();
}
```

To remember navigation information, the frame needs to be registered with the SuspensionManager. The OnLaunched method of the Application class is overridden, and after the Frame object is created it is registered with the SuspensionManager class. This way, the frame navigation information is saved on suspension, and the variable is filled when its state is restored. If the application was launched again after it was terminated previously (which is checked with the PreviousExecutionState property), the RestoreAsync method of the SuspensionManager is invoked to retrieve the navigation data from the frame. Before navigation to the MainPage, the Content property of the frame is checked to confirm that it is not null. If that's the case, the content is already filled from the restore. If a restore was not done, then navigation to the MainPage is initiated (code file LifecycleSample/App.xaml.cs):

```csharp
protected async override void OnLaunched(LaunchActivatedEventArgs args)
{
    // Do not repeat app initialization when already running, just ensure that
    // the window is active
    if (args.PreviousExecutionState == ApplicationExecutionState.Running)
    {
        Window.Current.Activate();
        return;
    }

    var rootFrame = new Frame();

    SuspensionManager.RegisterFrame(rootFrame, "AppFrame*");

    if (args.PreviousExecutionState == ApplicationExecutionState.Terminated)
    {
        await SuspensionManager.RestoreAsync();
    }

    // Create a Frame to act navigation context and navigate to the first page
    if (rootFrame.Content == null)
    {
        if (!rootFrame.Navigate(typeof(MainPage)))
        {
            throw new Exception("Failed to create initial page");
        }
    }
}
```

## Testing Suspension

Now you can start the application, navigate to another page, and then open other applications to wait until the application is terminated. With the Task Manager, you can see the suspended applications with the More details view if the Status Values option is set to “Show suspended status”. This is not an easy way to test suspension (because it can take a long time before the termination happens), however, and it would be nice to debug the different states.

Using the debugger, everything works differently. If the application would be suspended as soon as it doesn't have a focus, it would be suspended every time a breakpoint is reached. That's why suspension is disabled while running under the debugger. So the normal suspension mechanism doesn't apply. However, it's easy to simulate. If you open the Debug Location toolbar, there are three buttons for Suspend, Resume, and Suspend And Shutdown. If you select Suspend And Shutdown, and then start the application again, it continues from the previous state of ApplicationExecutionState.Terminated, and thus opens the page the user opened previously.

## Page State

Any data that was input by the user should be restored as well. For this demonstration, on page 2 an input field is created. The data representation of this input field is a simple Page2Data class with a
