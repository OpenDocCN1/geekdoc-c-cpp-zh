```
NSString *item = [self selectors][indexPath.row];
cell.textLabel.text = item;
cell.textLabel.textColor =
[UIColor performSelector:NSSelectorFromString(item)
withObject:nil];

cell.accessoryType = IS_IPAD ?
UITableViewCellAccessoryNone :
UITableViewCellAccessoryDisclosureIndicator;

return cell;
}

- (void)tableView:(UITableView *)tableView
didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
UITableViewCell *cell =
[tableView cellForRowAtIndexPath:indexPath];

if (IS_IPAD)
{
UINavigationController *nav =
[self.splitViewController.viewControllers lastObject];
UIViewController *controller = [nav topViewController];
controller.view.backgroundColor = cell.textLabel.textColor;
}
else
{
DetailViewController *controller =
[DetailViewController controller];
controller.view.backgroundColor = cell.textLabel.textColor;
controller.title = cell.textLabel.text;

[self.navigationController
pushViewController:controller animated:YES];
}
}
```