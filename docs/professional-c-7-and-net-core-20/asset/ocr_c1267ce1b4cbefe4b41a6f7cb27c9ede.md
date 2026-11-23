# Using the ListActivity

Next, you create an activity. Instead of deriving the activity from the `Activity` base class, now you use the `ListActivity` base class. `ListActivity` defines virtual properties and methods useful to select items in lists. When the `SomeDataListActivity` is created, a collection with sample data is created and stored within the `_items` field. In the `OnCreate` method, also the `ListAdapter` property of the base class is assigned to a new instance of the `SomeDataListAdapter`. In the `MainActivity`, the user interface for the activity was defined by a resource using `SetContentView`. Here, instead an adapter is used to supply the user interface. The activity also defines the overridden method `OnListItemClick` to display the selected item (code file `HelloAndroid/SomeDataListActivity.cs`):

```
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

# Implementing an Adapter

The `SomeDataListAdapter` is used to define the UI for the `SomeDataListActivity`. The heart of this class is the overridden method `GetView` that needs to return the view for every item in the list. This method receives the parent `ViewGroup` where the view for the item will be displayed. The `LayoutInflater` inflates an AXML file into a view. You can create the view for the items within the resources. The code sample makes use of a predefined AXML file for Android, `Android.Resource.Layout.SimpleListItem1` returns an ID for a predefined AXML file. This layout defines a simple item using a `TextView` element. The `TextView` element is accessed using the `FindViewById` where the `Text` property is assigned to information from the item (code file `HelloAndroid/SomeDataListAdapter.cs`):

```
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
```