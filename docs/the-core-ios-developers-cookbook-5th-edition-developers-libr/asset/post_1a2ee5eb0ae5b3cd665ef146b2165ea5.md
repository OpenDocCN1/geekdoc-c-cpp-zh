
![](img/7fb1770b24e24978c260ab0c4aeba5d4_530_0.png)

Figure 12-2 Recipe 12-1 creates a full-featured table with an absolute minimum of programming. Core Data powers all these features, from cell contents to section headers to the index.

## Note

Reset the simulator or delete the Hello World app from your devices between recipes in this chapter because they all use the same database file (Person.sqlite), which will persist in the Documents folder.

## Recipe 12-1 Building a Sectioned Table with Core Data

```objc
#pragma mark Data Source
// Number of sections
- (NSInteger)numberOfSectionsInTableView:(UITableView *)tableView
{
    return dataHelper.fetchedResultsController.sections.count;
}
// Rows per section
- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section
{
    id <NSFetchedResultsSectionInfo> sectionInfo =
    dataHelper.fetchedResultsController.sections[section];
    return sectionInfo.numberOfObjects;
}
```

```objc
// Return the title for a given section
- (NSString *)tableView:(UITableView *)tableView titleForHeaderInSection:(NSInteger)section
{
    NSArray *titles = [dataHelper.fetchedResultsController sectionIndexTitles];
    if (titles.count < section)
        return @"Error";
    return titles[section];
}
```

```objc
// Section index titles
- (NSArray *)sectionIndexTitlesForTableView:(UITableView *)aTableView
{
    return [dataHelper.fetchedResultsController sectionIndexTitles];
}
```

```objc
// Populate a cell for the index path
- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    UITableViewCell *cell =
    [tableView dequeueReusableCellWithIdentifier:@"cell" forIndexPath:indexPath];
    Person *person =
    (Person *)[dataHelper.fetchedResultsController objectAtIndexPath:indexPath];
    cell.textLabel.text = person.fullname;
    return cell;
}
```

```objc
#pragma mark Delegate
- (void)didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    // When a row is selected, update title accordingly
    Person *person =
    [(Person *)[[dataHelper fetchedResultsController] objectAtIndexPath:indexPath]];
    self.title = person.fullname;
}
```

### Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 12.

## Recipe: Search Tables and Core Data

Core Data stores are designed to work efficiently with NSPredicates. Predicates allow you to create fetch requests that select only managed objects that match the predicate's rule or rules. Adding a predicate to a fetch request limits the fetched results to matching objects. Recipe 12-2 takes advantage of the predicates introduced earlier in this chapter to add searching to a table view.

Users may search for entries whose last names match the search string they type. As the text in the search bar at the top of the table changes, the search bar's delegate receives a searchBar:textDidChange: callback. In turn, that callback method performs a new fetch, using that string as the basis for searching.

Only a few changes to Recipe 12-1 are required to support search within your table, as shown in Recipe 12-2:

- The loadView method adds a search controller; the viewDidAppear: method scrolls the search field out of sight.
- The section index expands to include a search icon, and the section for indexing method respects that icon by scrolling the search controller frame into view.
- The search bar delegate methods fetch new results whenever the search field contents change. They submit a new Core Data fetch requests and use those results to populate the table view.

Together, these few changes create a search field-powered table that responds to user-driven queries. As both Recipes 12-1 and 12-2 show, it takes surprisingly little work to make table views work with Core Data.

## Recipe 12-2 Using Fetch Requests with Predicates

```objc
// Section index titles plus search
- (NSArray *)sectionIndexTitlesForTableView:(UITableView *)aTableView
{
    if (aTableView == searchController.searchResultsTableView)
        return nil;
    return [[NSArray arrayWithObject:UITableViewIndexSearch] arrayByAddingObjectsFromArray:[dataHelper.fetchedResultsController sectionIndexTitles]];
}
```

```objc
// Allow scrolling to search bar
- (NSInteger)tableView:(UITableView *)tableView sectionForSectionIndexTitle:(NSString *)title atIndex:(NSInteger)index
{
    if (title == UITableViewIndexSearch)
    {
        [self.tableView scrollRectToVisible:searchController.searchBar.frame animated:NO];
        return -1;
    }
    return [dataHelper.fetchedResultsController.sectionIndexTitles indexOfObject:title];
}
```

```objc
// Return a cell specific to the table being shown
- (UITableViewCell *)tableView:(UITableView *)aTableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    [aTableView registerClass:[UITableViewCell class] forCellReuseIdentifier:@"cell"];
    UITableViewCell *cell =
    [aTableView dequeueReusableCellWithIdentifier:@"cell" forIndexPath:indexPath];
    Person *person = [dataHelper.fetchedResultsController objectAtIndexPath:indexPath];
    cell.textLabel.text = person.fullname;
    return cell;
}
```

```objc
// Handle cancel by fetching all data
- (void)searchBarCancelButtonClicked:(UISearchBar *)aSearchBar
{
    aSearchBar.text = @"";
    [dataHelper fetchData];
}
```

```objc
// Handle search field update by fetching matching entries
- (void)searchBar:(UISearchBar *)aSearchBar textDidChange:(NSString *)searchText
{
    [dataHelper fetchItemsWatching:aSearchBar.text forAttribute:@"surname" sortingBy:nil];
}
```

```objc
// Set up search and Core Data
- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.tableView = [[UITableView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];

    // Create a search bar
    UISearchBar *searchBar =
    [[UISearchBar alloc] initWithFrame:CGRectMake(0.0f, 0.0f, 0.0f, 44.0f)];
    searchBar.autocorrectionType = UITextAutocorrectionTypeNo;
    searchBar.autocapitalizationType = UITextAutocapitalizationTypeNone;
    searchBar.keyboardType = UIKeyboardTypeAlphabet;
    searchBar.delegate = self;
    self.tableView.tableHeaderView = searchBar;

    // Create the search display controller
    searchController = [[UISearchDisplayController alloc] initWithSearchBar:searchBar contentsController:self];
    searchController.searchResultsDataSource = self;
    searchController.searchResultsDelegate = self;

    // Establish Core Data
    dataHelper = [[CoreDataHelper alloc] init];
    dataHelper.entityName = @"Person";
    dataHelper.defaultSortAttribute = @"surname";

    // Check for existing data
    BOOL firstRun = [dataHelper hasStore];

    // Set up Core Data
    [dataHelper setupCoreData];
    if (firstRun)
    {
        [self initializeData];
    }

    [dataHelper fetchData];
    [self.tableView reloadData];
}
```

```objc
// Hide the search bar
- (void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];
    NSIndexPath *path = [NSIndexPath indexPathForRow:0 inSection:0];
    [self.tableView scrollToRowAtIndexPath:path atScrollPosition:UITableViewScrollPositionTop animated:NO];
}
```

### Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 12.

## Recipe: Adding Edits to Core Data Table Views

You've seen how table views integrate well with static data. Now it's time to bring that technology to the next level. Recipe 12-3 demonstrates how to add edits to both the table presentation and the Core Data store that's backing the table.

Much of this recipe should look familiar. Its code is based on the basic edits you read about in Chapter 9, “Creating and Managing Table Views.” Users can add new rows by tapping + and delete them by swiping or entering edit mode. All the remaining features, including the search table and the section index, remain in place.

In this recipe, the new data is loaded from a collection of fake contacts, courtesy of fakenamegenerator.com. When users tap +, the app loads a random name into the database from its collection.

You should make a number of adaptations to bring table edits into the Core Data world. Topics you should consider when building your table implementation include undo/redo support, user control limits, and using controller delegation for data updates.

### Adding Undo/Redo Support

Core Data simplifies table undo/redo support to an astonishing degree. It provides automatic support for these operations and requires little programming effort. Add this support by assigning an undo manager when you create a Core Data context:

```objc
_context = [[NSManagedObjectContext alloc] init];
_context.persistentStoreCoordinator = persistentStoreCoordinator;
_context.undoManager = [[NSUndoManager alloc] init];
_context.undoManager.levelsOfUndo = 999;
```

As with all other undo/redo support, your primary controller must become the first responder while it is onscreen. The standard suite of first responder methods includes canBecomeFirstResponder (respond YES), viewDidAppear: (the controller view
