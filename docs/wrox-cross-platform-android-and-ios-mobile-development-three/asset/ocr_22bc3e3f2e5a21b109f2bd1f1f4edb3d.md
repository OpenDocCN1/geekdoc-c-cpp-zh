UISearchDisplayController. Figure 6-19 shows all the automatically generated outlets for the App Delegate, Table View Controller, and Search Display Controller. The only two outlets that need to be defined by you are circled: MyTableView and MySearchDisplayController.

![](bbox=[0.07, 0.16, 0.86, 0.3])

FIGURE 6-19

# Enabling the Search Bar

After you have dragged the control onto the table view, you must add the following three things to enable the search bar:

+   A collection to hold the results matching the search criteria. This collection will be updated every time the search criteria change.

+   A UITableViewSource subclass to be used by the UITableView created by the search controller. This class will be responsible for displaying the results rows.

+   A UISearchDisplayDelegate subclass that can respond to events from the UISearchBarController. You must use the methods on this class to respond to search events, such as updating the results collection so that the UITableView can display them.

First, add a FilteredElements property to the AppDelegate that will be used to store the search results. This will be populated by the search controller and then displayed by the search controller's table view.

```
List<Element> FilteredElements { get; set; }
```

You must then implement a UITableViewSource that will use the FilteredElements collection as its data, as shown in Listing 6-8. To access the collection you can pass the AppDelegate into the class and reference the FilteredElements property.

# LISTING 6-8: UITableViewSource to support searching (Tables07/Main.cs)

```
class MySearchResultsSource : UITableViewSource
{
    AppDelegate _appd;
    public MySearchResultsSource (AppDelegate appd)
    {

```