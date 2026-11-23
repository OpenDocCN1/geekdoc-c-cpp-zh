
![](img/f39ef1cbdb002552be11a83e02969baf_1368_0.png)

FIGURE 37-4

## Activity

With Android, a user interface screen maps to an activity. Create an activity for every view. Android development makes use of the MVC (Model-View-Controller) pattern. The activity class is the controller. The code sample shows the MainActivity—the activity for the main view. Every activity derives from the Activity class or a class that itself derives from Activity. With this class, you can override lifecycle methods offered by the Activity base class. The OnCreate method is invoked when the activity is created. Invoking the method SetContentView defines the user interface that is defined for this activity. The UI is defined within resources, as covered in the next section (code file HelloAndroid/MainActivity.cs):

```csharp
[Activity(Label = "HelloAndroid", MainLauncher = true)]
public class MainActivity : Activity
{
}
```

```csharp
protected override void OnCreate(Bundle savedInstanceState)
{
    // base.OnCreate(savedInstanceState);
    // ...
    // Set our view from the "main" layout resource
    SetContentView(Resource.Layout.Main);
}
```

The activity defines the lifecycle of the Android app. Lifecycle methods of an activity are listed in the following table.

| METHOD | DESCRIPTION |
|---|---|
| OnCreate | This method is invoked when an activity is created, with the main activity when the user starts the app. Views are created at this stage. The lifetime of the activity is defined between OnCreate and OnDestroy. This method receives a Bundle with the parameter. Bundles can be used to pass data between activities, and it's used to recover data after a restart. The method OnSaveInstanceState is invoked before the activity is put into the background state, so you can write the data with this method before recovering it in OnCreate. Create views, initialize variables, and bind data to lists at this stage. |
| OnStart | After OnCreate, OnStart is invoked. This method also is invoked when the activity is restarted after it was stopped. With a restart, first OnRestart is invoked before OnStart. The visible lifetime of the activity is defined between OnStart and OnStop. Set data you need before the activity becomes visible. |
| OnResume | The next method after OnStart is OnResume. After OnResume, the activity is in the running state. The foreground lifetime of the activity is defined between OnResume and OnPause. Here you can start animations, display alerts, listen for GPS updates, add event handlers to external events, which are tasks needed before the activity goes into the foreground. |
| OnPause | When another activity comes into the foreground, OnPause is invoked. If the user returns to the activity, and it is in the foreground again, the next method is OnResume. Release resources you allocated with OnResume. The implementation of this method should be fast, as the next activity for the user starts only when the OnPause method is completed. |
| OnStop | If the activity is completely hidden, OnStop is invoked. If the user navigates to the activity again, the next methods called are OnRestart and OnStart. Release resources you allocated with OnStart. |
| OnDestroy | The activity is destroyed by the system and no longer can use resources. Many apps don't override this method as cleaning up resources is already done in OnStop and OnPause. If you have a long-running resource, such as a background thread started in OnCreate, you should reset state here. This method is not guaranteed to be called. The activity can be killed by the user or the OS, and OnDestroy is not invoked. |

## Resources

In the Solution Explorer, you can see the Resources folder with several subfolders. The drawable folder is used to store images. The views are defined in the layout folder, and the values folder contains simple strings.

In the sample code, the strings are updated to contain a string for a button text, the app name, and a string that identified by the name hello (code file HelloAndroid/Resources/values/Strings.xml):

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="main_button_text">Click Me!</string>
    <string name="app_name">Hello Android</string>
    <string name="hello">Hello Android</string>
    <string name="somedata_clickeditem_title">Clicked Item</string>
</resources>
```

Views are defined using AXAML files, which have similarities to XAML files. The LinearLayout is a layout control that arranges its child elements. You can compare the LinearLayout to the StackPanel class; it has the same functionality. With the sample app, inside the layout a Button control is added. You can drag the Button control from the toolbox to the designer. The android prefix with the attributes is the alias for the namespace http://schemas.android.com/apk/res/android. With the Button, the text is set to the resource string main_button_text from the string resources, the width is set to match the width of the parent, and the height to wrap to a new line in case it doesn't fit in one line. Assigning the id to @+id/button1 creates a new ID with the name button1. +id is the shortcut notation to create a new ID in the designer generated file Resource.Designer.cs to access the button (code file HelloAndroid/Resources/Layout/Main.axaml):

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:minWidth="25px"
    android:minHeight="25px">
    <Button
        android:text="@string/main_button_text"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:id="@+id/button1" />
</LinearLayout>
```

Within the activity, you can access the button control using the FindViewById method from the base class Activity, passing the ID that is referenced via Resource.Id.button1. With the code snippet, the button is retrieved adding a Click event handler. The implementation of the handler shows a notification to the user (code file HelloAndroid/MainActivity.cs):

```csharp
protected override void OnCreate(Bundle savedInstanceState)
{
    base.OnCreate(savedInstanceState);
    SetContentView(Resource.Layout.Main);
    Button button1 = FindViewById<Button>(Resource.Id.button1);
    button1.Click += (sender, e) =>
    {
        Toast.MakeText(ApplicationContext, "Hello Android!",
            ToastLength.Long).Show();
    };
}
```

When you run the app in the simulator or on your physical device, the button displays, and you can click it to see a toast as shown in Figure 37-5.

![](img/f39ef1cbdb002552be11a83e02969baf_1371_0.png)

## Displaying Lists

A common scenario is to navigate to pages, and to display lists. This is shown with the next enhancement of the app. For doing this, let's first create a model.

### Defining a Model

The model is a simple class defining a few properties and overriding the ToString method (code file HelloAndroid/Models/SomeData.cs):

```csharp
public class SomeData
{
    public int Number { get; set; }
    public string Text { get; set; }
    public override string ToString() => $"{Number} {Text}";
}
```

## Using the ListActivity

Next, you create an activity. Instead of deriving the activity from the `Activity` base class, now you use the `ListActivity` base class. `ListActivity` defines virtual properties and methods useful to select items in lists. When the `SomeDataListActivity` is created, a collection with sample data is created and stored within the `_items` field. In the `OnCreate` method, also the `ListAdapter` property of the base class is assigned to a new instance of the `SomeDataListAdapter`. In the `MainActivity`, the user interface for the activity was defined by a resource using `SetContentView`. Here, instead an adapter is used to supply the user interface. The activity also defines the overridden method `OnListItemClick` to display the selected item (code file `HelloAndroid/SomeDataListActivity.cs`):

```csharp
[Activity(Label = "SomeDataListActivity")]
public class SomeDataListActivity : ListActivity
{
    private IList<SomeData> _items;
    protected override void OnCreate(Bundle savedInstanceState)
    {
        base.OnCreate(savedInstanceState);

        _items = Enumerable.Range(0, 100)
            .Select(i => new SomeData { Number = i, Text = $"sample {i}" })
            .ToList();
        ListAdapter = new SomeDataListAdapter(this, _items);
    }

    protected override void OnListItemClick(ListView l, View v, int position,
        long id)
    {
        //... Implementation of the OnListItemClick event handler
    }
}
```

## Implementing an Adapter

The `SomeDataListAdapter` is used to define the UI for the `SomeDataListActivity`. The heart of this class is the overridden method `GetView` that needs to return the view for every item in the list. This method receives the parent `ViewGroup` where the view for the item will be displayed. The `LayoutInflater` inflates an AXML file into a view. You can create the view for the items within the resources. The code sample makes use of a predefined AXML file for Android, `Android.Resource.Layout.SimpleListItem1` returns an ID for a predefined AXML file. This layout defines a simple item using a `TextView` element. The `TextView` element is accessed using the `FindViewById` where the `Text` property is assigned to information from the item (code file `HelloAndroid/SomeDataListAdapter.cs`):

```csharp
public class SomeDataListAdapter : BaseAdapter
{
    private readonly Activity _activity;
    private readonly IList<SomeData> _items;

    public SomeDataListAdapter(Activity activity, IList<SomeData> items)
    {
        _activity = activity;
        _items = items;
    }

    public override Java.Lang.Object GetItem(int position) => position;
}
```
