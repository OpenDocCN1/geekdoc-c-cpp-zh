# Recipe 13-5 JSON Data

```
#define WXFORECAST @"http://api.openweathermap.org/data/2.5/\\
forecast/daily?q=%@&units=Imperial&cnt=7&mode=json"
#define LOCATION @"Fairbanks"
```

```
// Return a cell for the index path
// (UITableViewCell *)tableView:(UITableView *)aTableView
cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    // Top level dictionary for the forecast data
    NSDictionary *top = [items objectAtIndex:indexPath.row];

    // The date of this forecast under top
    NSString *unixtime = [top[@"dt"];

    // The weather dictionary that includes the sky description
    NSDictionary *weather = top[@"weather"][0];

    // The sky description string under weather
    NSString *wxDescription = weather[@"description"];

    // Convert the unixtime to something we can use
    NSDate *wxDate = [NSDate dateWithTimeIntervalSince1970:
                      (unixtime doubleValue)];

    UITableViewCell *cell = [self.tableView
                             dequeueReusableCellWithIdentifier:@"*cell*"];
    if (cell == nil)
    {
        cell = [[UITableViewCell alloc]
                initWithStyle:UITableViewCellStyleSubtitle
                reuseIdentifier:@"*cell*"];
    }
    cell.textLabel.text = wxDescription;
    cell.detailTextLabel.text =
    [dateFormatter stringFromDate:wxDate];
    return cell;
}
```

```
#pragma mark - Web Service Download

- (void)loadWebService
{
    self.title = LOCATION;

    // Start the refresh control
    [self.refreshControl beginRefreshing];
}
```