
![](img/7fb1770b24e24978c260ab0c4aeba5d4_384_0.png)

Figure 9-1 Recipe 9-1 builds this basic table view.

## Data Source Methods

To display a table, even a basic flat one like the one that Recipe 9-1 builds, every table data source must implement three core instance methods. These methods define how the table is structured and provides content for the table:

- numberOfSectionsInTableView:—Tables can display their data in sections or as a single list. For flat tables, return 1. This indicates that the entire table should be presented as one single list. For sectioned lists, return a value of 2 or higher.

- tableView:numberOfRowsInSection:—This method returns the number of rows for a given section. For Recipe 9-1's flat list, this method returns the number of rows for the entire table. For more complex lists, you need to provide a way to report back per section. Core Data provides especially simple sectioned table integration, as you'll read about in Chapter 12, “A Taste of Core Data.” As with all counting in iOS, section ordering starts with 0 as the first section.

- tableView:cellForRowAtIndexPath:—This method returns a cell to the calling table. Use the index path's row and section properties to determine which cell to provide and make sure to take advantage of reusable cells where possible to minimize memory overhead.

## Responding to User Touches

Recipe 9-1 responds to the user in the tableView:didSelectRowAtIndexPath: delegate method. This recipe's implementation updates the view controller's title and enables both bar buttons for searching and deselecting. These buttons remain enabled as long as there's a valid selection. If the user chooses the Deselect option, this code calls deselectRowAtIndexPath: animated: and disables both buttons.

> **Note**
> 
> When you want a table cell to ignore user touches, set the cell's selectionStyle property to UITableViewCellSelectionStyleNone. This disables the gray overlay that displays on the selected cell. The cell is still selected but will not highlight on selection in any way. If selecting the cell produces some kind of side effect other than presenting information, this may not be the best approach.

## Recipe 9-1 Building a Basic Table

```
@implementation TestBedViewController
{
    UIFont *imageFont;
    NSArray *items;
}

// Number of sections
- (NSInteger)numberOfSectionsInTableView:(UITableView *)aTableView
{
    return 1;
}

// Rows per section
- (NSInteger)tableView:(UITableView *)aTableView numberOfRowsInSection:(NSInteger)section
{
    return items.count;
}

// Return a cell for the index path
- (UITableViewCell *)tableView:(UITableView *)aTableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
UITableViewCell *cell = [self.tableView
    dequeueReusableCellWithIdentifier:@"cell"
    forIndexPath:indexPath];

// Cell label
cell.textLabel.text = items[indexPath.row];

// Cell image
NSString *indexString =
    [NSString stringWithFormat:@"%02d", indexPath.row];
cell.imageView.image =
    [UIImage imageNamed:indexString, imageFont, 6.0f];

return cell;
}
```

```
// On selection, update the title and enable find/deselect
// (void)tableView: (UITableView *)aTableView
    didSelectRowAtIndexPath: (NSIndexPath *)indexPath
{
UITableViewCell *cell =
    [self.tableView cellForRowAtIndexPath:indexPath];
self.title = cell.textLabel.text;
self.navigationItem.rightBarButtonItem.enabled = YES;
self.navigationItem.leftBarButtonItem.enabled = YES;
}
```

```
// Deselect any current selection
// (void)deselect
{
NSArray *paths = [self.tableView indexPathsForSelectedRows];
if (!paths.count) return;

NSIndexPath *path = paths[0];
[self.tableView deselectRowAtIndexPath:path animated:YES];
self.navigationItem.rightBarButtonItem.enabled = NO;
self.navigationItem.leftBarButtonItem.enabled = NO;

self.title = nil;
}
```

```
// Move to the selection
// (void)find
{
[self.tableView scrollToNearestSelectedRowAtScrollPosition:
    UITableViewScrollPositionTop animated:YES];
}
```

```
// Set up table
- (void)viewDidLoad
{
[super viewDidLoad];
self.view.backgroundColor = [UIColor whiteColor];
self.navigationItem.rightBarButtonItem =
BARBUTTON(@"Deselect", @selector(deselect));
self.navigationItem.leftBarButtonItem =
BARBUTTON(@"Find", @selector(find));
self.navigationItem.rightBarButtonItem.enabled = NO;
self.navigationItem.leftBarButtonItem.enabled = NO;
imageFont = [UIFont fontWithName:@"Futura" size:18.0f];
[self.tableView registerClass:[UITableViewCell class]
forCellReuseIdentifier:@"Cell"];
items = @[@"Alpha Bravo Charlie Delta Echo Foxtrot Golf \\
Hotel India Juliet Kilo Lima Mike November Oscar Papa \\
Quebec Romeo Sierra Tango Uniform Victor Whiskey Xray \\
Yankee Zulu", componentsSeparatedByString:@" "];
}
@end
```

## Get This Recipe's Code

To find this recipe’s full sample project, point your browser to https://github.com/erica/OS-7-Cookbook and go to the folder for Chapter 9.

## Table View Cells

The UITableViewCell class offers four utilitarian base styles, which are shown in Figure 9-2. This class provides two text label properties: a primary textLabel and a secondary detailTextLabel, which is used for creating subtitles. The four styles are as follows:

- **UITableViewCellStyleDefault**—This cell offers a single left-aligned text label and an optional image. When images are used, the label is pushed to the right, decreasing the amount of space available for text. You can access and modify detailTextLabel, but it is not shown onscreen.

- **UITableViewCellStyleValue1**—This cell style offers a large black primary label on the left side of the cell and a slightly smaller, gray subtitle detail label to its right.

- UITableViewCellStyleValue2—This kind of cell consists of a small primary label on the left, displayed with the current tintColor, and a small black subtitle detail label to its right. The small width of the primary label means that most text will be cut off by an ellipsis. This cell does not support images.

- UITableViewCellStyleSubtitle—This cell pushes the standard text label up a bit to make way for the smaller detail label beneath it. Both labels display in black. Like the default cell, the subtitle cell offers an optional image.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_388_0.png)

Figure 9-2 Cocoa Touch provides four standard cell types, several of which support optional images.

## Selection Style

Tables enable you to set the selectionStyle for the selected cell. In iOS 7, despite the name, UITableViewCellSelectionStyleBlue and UITableViewCellSelectionStyleGray both result in a light gray background for the selected cell. If you'd rather not show a selection, use UITableViewCellSelectionStyleNone. The cell can still be selected, but the gray background will not display.

## Adding Custom Selection Traits

When a user selects a cell, Cocoa Touch helps you emphasize the cell's selection. Customize a cell's selection behavior by updating its traits to stand out from its fellows. There are two ways to do this.

The selectedBackgroundView property allows you to add controls and other views to just the currently selected cell. This works in a similar manner to the accessory views that appear when a keyboard is shown. You might use the selected background view to add a preview button or a purchase option to the selected cell.

The cell label's highlightedTextColor property lets you choose an alternative text color when the cell is selected.

## Recipe: Creating Checked Table Cells

Accessory views expand normal UITableViewCell functionality. Check marks create interactive one-of-n or n-of-n selections, as shown in Figure 9-3. With these kinds of selections, you can ask your users to pick what they want to have for dinner or choose which items they want to update.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_389_0.png)

Figure 9-3 Check mark accessories offer a convenient way of making one-of-n or n-of-n selections from a list.
