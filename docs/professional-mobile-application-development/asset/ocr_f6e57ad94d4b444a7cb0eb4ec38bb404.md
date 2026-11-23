```
```csharp
private void AddLeagueTab (string tabText)
{
    var tab = this.ActionBar.NewTab ();
    tab.SetText (tabText);

    tab.TabSelected += delegate(object sender, ActionBar.TabEventArgs e) {
        m_leagueTab = new LeagueTab();
        e.FragmentTransaction.Add (Resource.Id.fragmentContainer, m_leagueTab);
        e.FragmentTransaction.Remove(m_vixenTab);
    };

    this.ActionBar.AddTab (tab);
}
```
```

# Getting The Vixens Roster

With the user interface complete, you can now complete the logic to render the data on the screen for the Vixens tab. The user interface that will be inflated for the Vixens tab is the Tab_axml. If you remember, this layout file contains only a ListView control:

```
```csharp
var view = inflater.Inflate (Resource.Layout.Layout_tab, container, false);
```
```

To get the roster for the Lansing Derby Vixens, you call the static GetRoster function found within the Network class. This code is identical to the logic that was created for the MonoTouch app:

```
```csharp
List<DerbyName> fullDerbyNameData = Network.GetRoster(teamName);
```
```

After the user interface has been inflated and the data has been received, you can bind the data to the ListView:

```
```csharp
derbyData.Adapter = new ArrayAdapter<string> (container.Context,
    Resource.Layout.list_item, data.ToArray());
```
```

The following code shows the entire OnCreateView function for the Vixens tab:

```
```csharp
public override View OnCreateView (LayoutInflater inflater, ViewGroup container,
    Bundle savedInstanceState)
{
    base.OnCreateView (inflater, container, savedInstanceState);

    var view = inflater.Inflate (Resource.Layout.tab, container, false);
    var derbyData = view.FindViewById<ListView> (Resource.Id.DerbyData);
    string teamName = "Lansing Derby Vixens";

    List<DerbyName> fullDerbyNameData = Network.GetRoster(teamName);
    List<string> data = new List<string>();
    fullDerbyNameData.ForEach(derbyName => data.Add(derbyName.Name));

    derbyData.Adapter = new ArrayAdapter<string> (container.Context,
        Resource.Layout.list_item, data.ToArray());

    return view;
}
```
```