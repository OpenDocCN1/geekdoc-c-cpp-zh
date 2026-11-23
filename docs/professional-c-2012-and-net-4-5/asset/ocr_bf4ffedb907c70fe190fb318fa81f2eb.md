The method ExceptWith removes all private teams from the allTeams set:

```
allTeams.ExceptWith(privateTeams);
Console.WriteLine();
Console.WriteLine("No private team left");
foreach (var team in allTeams)
{
    Console.WriteLine(team);
}
```

The remaining elements in the collection do not contain any private team:

+   Ferrari
+   McLaren
+   Mercedes

# OBSERVABLE COLLECTIONS

In case you need information when items in the collection are removed or added, you can use the ObservableCollection<T> class. This class was defined for WPF so that the UI is informed about collection changes; therefore, this class is defined in the assembly WindowsBase and you need to reference it. The namespace of this class is System.Collections.ObjectModel.

ObservableCollection<T> derives from the base class Collection<T> that can be used to create custom collections and it uses List<T> internal. From the base class, the virtual methods SetItem and RemoveItem are overridden to fire the CollectionChanged event. Clients of this class can register to this event by using the interface INotifyCollectionChanged.

The next example demonstrates using an ObservableCollection<string> where the method Data_CollectionChanged is registered to the CollectionChanged event. Two items are added to the end — one item is inserted, and one item is removed (code file ObservableCollectionSample/Program.cs):

```
var data = new ObservableCollection<string>();
data.CollectionChanged += data_CollectionChanged;
data.Add("One");
data.Add("Two");
data.Insert(1, "Three");
data.Remove("One");
```

The method Data_CollectionChanged receives NotifyCollectionChangedEventArgs containing information about changes to the collection. The Action property provides information if an item was added or removed. With removed items, the oldItems property is set and lists the removed items. With added items, the newItems property is set and lists the new items:

```
static void Data_CollectionChanged(object sender,
    NotifyCollectionChangedEventArgs e)
{
    Console.WriteLine("action: {0}', e.Action.ToString());
    if (e.OldItems != null)
    {
    Console.WriteLine('starting index for old item(s): {0}',
    e.OldStartingIndex);
    Console.WriteLine('old item(s):');
    foreach (var item in e.OldItems)
```