# Getting the Leagues and TeamName

The logic for creating the Leagues tab is similar to the logic used for creating the Vixens tab. First you call the static function GetLeagues found within the Network class to retrieve a list of leagues. Again this code is identical to the logic used in the MonoTouch Derby App to retrieve the leagues.

Also, the ItemClick event on the derbyData list view has been wired so that when it is clicked, a new activity is started that will display the roster for the team that was selected. To accomplish this, you create a new Intent, and save the TeamName as an extra that is pushed to the newly created activity:

```
derbyData.ItemClick += delegate (object sender, ItemEventArgs args) {
    string TeamName = ((TextView)args.View).Text;
    Intent rosterlist = new Intent(container.Context, typeof(LeagueRoster));
    rosterlist.PutExtra("TeamName", teamName);
    this.StartActivity(rosterlist);
};
```

The entire OnCreateView function for the Leagues tab is shown here:

```
public override View OnCreateView (LayoutInflater inflater, ViewGroup container,
    Bundle savedInstanceState)
{
    base.OnCreateView (inflater, container, savedInstanceState);

    var view = inflater.Inflate (Resource.Layout.tab_container, container, false);
    var derbyData = view.FindViewById<ListView> (Resource.Id.DerbyData);

    List<League> fullLeagueData = Network.GetLeagueData ();
    List<string> data = new List<string> ();
    fullLeagueData.ForEach(league => data.Add(league.LeagueName));

    DerbyData.Adapter = new ArrayAdapter<string> (container.Context,
        Resource.Layout.list_item, data.ToArray());

    derbyData.ItemClick += delegate (object sender, ItemEventArgs args) {
        string teamName = ((TextView)args.View).Text;
        Intent rosterlist = new Intent(container.Context, typeof(LeagueRoster));
        rosterlist.PutExtra("TeamName", teamName);
        this.StartActivity(rosterlist);
    };

    return view;
}
```

# Getting The Team Roster

The pattern of pushing data to a list view should be starting to look very familiar to you by now. The team roster view again is the same concept. The LeagueRoster class inherits from ListActivity so there is no need to inflate the user interface that contains the ListView control.