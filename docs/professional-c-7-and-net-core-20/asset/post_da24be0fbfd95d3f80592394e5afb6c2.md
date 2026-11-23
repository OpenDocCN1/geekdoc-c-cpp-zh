
```csharp
public override long GetItemId(int position) => position;
public override View GetView(int position, View convertView,
    ViewGroup parent)
{
    var view = convertView;
    if (view == null)
    {
        view = activity.LayoutInflater
            .Inflate(Android.Resource.Id.SimpleListItem1, null);
    }
    view.FindViewById<TextView>(Android.Resource.Id.Text1).Text =
        $"{_items[position].Number}: {_items[position].Text}";
    return view;
}
public override int Count => _items.Count;
```

> NOTE To know how the SimpleListItem1 and other predefined layouts are defined, check https://github.com/aosp-mirror/platform_frameworks_base/tree/master/core/res/res/layout.

## Navigation with Android

To navigate to the SomeDataList activity, with Android you need to start the activity passing the activity type. This is done from the showListButton in the MainActivity (code file HelloAndroid/MainActivity.cs):

```csharp
showListButton.Click += (sender, e) =>
{
    StartActivity(typeof(SomeDataListActivity));
};
```

When you run the app, you can see the item list returned from the SomeDataListAdapter with the predefined SimpleListItem1 in Figure 37-6.

## Showing a Message

With the first button in the Android app, a Toast was shown after the button had been clicked. How can you display something like a MessageDialog from UWP? With Android, you have the AlertDialog. This dialog is used when you click on an item in the list.

Before you can use the dialog, you need to create it. For creation of the AlertDialog, the inner Builder class needs to be instantiated. Using AlertDialog.Builder, you can define the message to display using SetMessage and the title using SetTitle. To define what buttons should be shown, the builder class defines methods such as SetNeutralButton, SetPositiveButton, and SetNegativeButton. You can even create a multiple-choice selection SetMultiChoiceItems. In the code snippet, the SetNeutralButton is set by using the predefined resource string Android.Resource.String.Ok. After the builder is configured, the AlertDialog is created from the Create method of the builder. Finally, just the Show method needs to be invoked to display the dialog (code file HelloAndroid/SomeDataListActivity.cs):

```csharp
protected override void OnListItemClick(ListView l, View v, int position,
    long id)
{
    AlertDialog.Builder builder = new AlertDialog.Builder(this);
    builder.SetMessage($"clicked {_items[position]}")
        .SetTitle(Resource.String.someDataListActivity_title);
    builder.SetNeutralButton(Android.Resource.String.Ok, (sender, e) =>
    { // user clicked the ok button
    });
    AlertDialog dialog = builder.Create();
    dialog.Show();
}
```

When you run the app, you can see the AlertDialog as shown in Figure 37-7.

![](img/f39ef1cbdb002552be11a83e02969baf_1374_0.png)

### FIGURE 37-6

![](img/f39ef1cbdb002552be11a83e02969baf_1374_1.png)

### FIGURE 37-7

Building apps with Android offers some interesting aspects, but the development is very different to creating Windows apps. How does a similar scenario look like with the iPhone?

## iOS Foundation

Using Android, iOS, the app HelloIOS is created. To create and build this app, you need to have a Mac in place with Xcode installed, so the build process can use the Xcode engine. The app created is started using the Single View App (iPhone) project template.

The generated file Info.plist contains information about the app that is like the package.manifest file you’ve seen with Windows apps (see Figure 37-8). Here, you can configure the deployment target to support—the iOS version you support with your app, add visual assets for icons, configure capabilities (e.g. when background functionality is needed), and configure document types that are used to start the app.

![](img/f39ef1cbdb002552be11a83e02969baf_1375_0.png)

### FIGURE 37-8

## iOS App Structure

With the generated code you’ll see a Main method as the entry point of the app. Invoking the static Main method of the UIApplication class, the message loop is started to react to events. This requires the name of the application delegate that handles the events (code file HelloIOS/Main.cs):

```csharp
public class Application
{
    static void Main(string[] args)
    {
        UIApplication.Main(args, null, "AppDelegate");
    }
}
```

The AppDelegate class defines the lifecycle of the app. You can implement functionality for initialization when the app starts before it can be used (FinishedLaunching), the app will be informed when it moves from the active to the inactive state (for example, a phone call arriving) with OnResignActivation, when the user moves another app to the front (DidEnterBackground) to save user data, when the app moves back to the foreground (WillEnterForeground, when the app gets activated (OnActivated) to restart pause tasks and refresh the user interface, and when the app will be terminated (WillTerminate) to save data (code file HelloIOS/AppDelegate.cs):

```csharp
[Register("AppDelegate")]
public class AppDelegate : UIApplicationDelegate
{
    public override UIWindow Window
    {
        get;
        set;
    }

    public override bool FinishedLaunching(UIApplication application,
        NSDictionary launchOptions)
    {
        return true;
    }

    public override void OnResignActivation(UIApplication application)
    {
    }

    public override void DidEnterBackground(UIApplication application)
    {
    }

    public override void WillEnterForeground(UIApplication application)
    {
    }

    public override void OnActivated(UIApplication application)
    {
    }

    public override void WillTerminate(UIApplication application)
    {
    }
}
```

## Storyboard

iOS apps are based on the MVC pattern as well. However, with iOS the user interface is organized around Storyboards. A Storyboard defines the flow of the user interaction with the views. With the Storyboard designer (see Figure 37-9), you can use the Toolbox to add controllers and controls to the storyboard (see Figure 37-10).

When you add controls to a view—for example, a button—you can specify the properties (see Figure 37-11), the layout, and events (see Figure 37-12). Instead of assigning a click event to a button, you can use Touch Down or Touch Up Inside. Touch Up Inside is fired when a touch event in the button ends within the button. Touch Up Outside is fired when a touch event inside the button ends outside of the button (for example, the user moves the finger to outside of the button). Touch Down is fired before Touch In events and is always fired on a touch. For a typical click event, use Touch Up Inside.

![](img/f39ef1cbdb002552be11a83e02969baf_1377_0.png)

### FIGURE 37-9

![](img/f39ef1cbdb002552be11a83e02969baf_1378_0.png)

### FIGURE 37-10

In the Storyboard designer, you can access the controller associated with the view by clicking an icon in the lower-left corner of the view; this shows the properties of the associated controller (see Figure 37-13). As you select the ViewController, you can see that the Is Initial View Controller setting is enabled. This setting makes this view the initial UI.

The Storyboard designer creates an XML file, where the Button is defined with the button element, and the click event with a connection and an action. The selector defined with the action defines a partial method in the designer-generated code file of the associated controller:

```xml
<connections>
    <action selector="onButtonClick:" destination="BYZ-38-tor" id="1110"
          eventType="touchUpInside"/>
</connections>
```

## Controller

The controller class associated with the view of the storyboard derives from the base class UIViewController. The controller manages the interaction between the model and the views of the app.

The base class UIViewController manages the layout of the views, including sizing and responding to orientation changes. In this file you also implement the handlers to react on events from the UI elements as shown next (code file HelloIOS/UIViewController.cs):

```csharp
public partial class ViewController : UIViewController
{
    public ViewController(IntPtr handle) : base(handle)
    {
    }

    public override void ViewDidLoad()
    {
        base.ViewDidLoad();
    }

    public override void DidReceiveMemoryWarning()
    {
        base.DidReceiveMemoryWarning();
    }

    //...
}
```

![](img/f39ef1cbdb002552be11a83e02969baf_1379_0.png)

### FIGURE 37-11
