```
// Create a search bar
searchBar = [[UISearchBar alloc]
             initWithFrame:CGRectMake(0.0, 0.0, width, 44.0f)];
searchBar.autocorrectionType = UITextAutocorrectionTypeNo;
searchBar.autocapitalizationType = UITextAutocapitalizationTypeNone;
searchBar.keyboardType = UIKeyboardTypeAlphaNumeric;
self.tableView.tableHeaderView = searchBar;
```

```
// Create the search display controller
searchController = [[UISearchDisplayController alloc]
                    initWithSearchBar:searchBar contentsController:self];
searchController.searchResultsDataSource = self;
searchController.searchResultsDelegate = self;
```

# Registering Cells for the Search Display Controller

When dequeuing, register cell types for each table view in your application. That includes the search display controller's built-in table. Forgetting this step and assuming you can dequeue a cell from self.tableView sets you up for a rather nasty crash. Here's how you might register cell classes for both tables:

```
// Register cell classes
[self.tableView registerClass:[UITableViewCell class]
             forCellReuseIdentifier:@"cell"];
[searchController.searchResultsTableView registerClass:[UITableViewCell class]
             forCellReuseIdentifier:@"cell"];
```

A new issue in iOS 7 requires a change in the timing of cell class registration. When retrieving the cells in the tableView:cellForRowAtIndexPath: data source method, the search table provided is freshly created; any previously created registrations are lost. The easiest way to resolve this is to register your cell class at the very beginnings of method. This doesn't feel like an efficient approach, but it ensures the availability of the cell class registration until Apple provides a more elegant method.

As you can see in the recipe code, workarounds are used for cases where iOS confuses which table it's requesting cells for.

# Building Searchable Data Source Methods

The number of items displayed in a table changes as users search. A shorter search string generally matches more items than a longer one. You report the current number of rows for each table. The number of rows changes as the user updates text in the search field. To detect whether the table view controller or the search display controller is currently in charge, check the passed table view parameter. Adjust the row count accordingly: