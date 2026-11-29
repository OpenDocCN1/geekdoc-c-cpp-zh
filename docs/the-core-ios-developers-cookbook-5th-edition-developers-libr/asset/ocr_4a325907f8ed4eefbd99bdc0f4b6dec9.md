```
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
```