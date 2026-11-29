```
// Handle the Cancel button by resetting the search text
- (void)searchBarCancelButtonClicked:(UISearchBar *)aSearchBar
{
    [searchBar setText:@""];
}

// Titles only for the main table
- (NSString *)tableView:(UITableView *)aTableView
    titleForHeaderInSection:(NSInteger)section
{
    if (aTableView == searchController.searchResultsTableView)
        return nil;

    return [crayons nameForSection:section];
}

// Upon appearing, scroll away the search bar
// (void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];

    NSIndexPath *path =
        [NSIndexPath indexPathForRow:0 inSection:0];
    [self.tableView scrollToRowAtIndexPath:path
        atScrollPosition:UITableViewScrollPositionTop
        animated:NO];
}
```

# Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 9.

# Recipe: Adding Pull-to-Refresh to Your Table

Pull-to-refresh is a widely used app feature that has become popular in the App Store over the past few years. It lets you refresh tables by pulling down their tops enough to indicate a request. It is so intuitive to use that many wondered why Apple didn't add it to its UITableViewController class. In iOS 6, though, Apple created a highly stylized and stretch-animated refresh control. With iOS 7, the stretchable control was replaced with a more traditional activity indicator with a slightly expanded animation to provide feedback on the state of the control (see Figure 9-8).

The new UITableRefreshControl class provides an extremely handy control that initiates a table view's refresh. Recipe 9-6 demonstrates how to add it to your applications. Create a new instance and assign it to a table view controller's refreshControl property. The control