

首先创建一个名为 VixensViewController 的新类：

```
@interface VixensViewController : UITableViewController
@property(nonatomic, retain) NSArray *listData;
@end
```

在实现文件的 viewDidLoad 方法中，添加访问 Web 服务并获取 Lansing Derby Vixens 队名单的逻辑。注意 URL 中包含的过滤条件。

```
- (void)viewDidLoad
{
    [super viewDidLoad];
    NSMutableArray *array = [[NSMutableArray alloc] init];
    // go out to the service and get the data
    NSError *error = nil;
    NSURL *derbyService = [NSURL URLWithString:
        @"http://derbynames.gravityworkdesign.com/DerbyNamesService.svc/
        DerbyNames?$filter=League%20eq%20'Lansing%20Derby%20Vixens'"];
    NSArray *data = [NSData dataWithContentsOfURL:derbyService];
    // Use native functions to parse the JSON
    NSDictionary *derbyNames = [NSJSONSerialization
        JSONObjectWithData:data options:NSJSONReadingMutableLeaves error:&error];
    NSArray *derbyNameDetail = [derbyNames objectForKey:@"d"];
    // loop through all of the derby objects only add the name object to the array
    for (NSDictionary *derbyItem in derbyNameDetail) {
        NSString *name = [derbyItem objectForKey:@"Name"];
        NSString *league = [derbyItem objectForKey:@"League"];
        NSString *number = [derbyItem objectForKey:@"Number"];
        NSLog(@"%@-%@-%@", name, league, number);
        [array addObject:name];
    }
    self.listData = array;
}
```

iOS 5 是 iOS SDK 中第一个内置支持解析 JSON 字符串的版本。这很棒，因为你不需要依赖第三方工具。方法中的最后一行 self.listData = array; 设置了你将用于将数据绑定到表视图的数据。

为了让表视图知道需要选择多少行，你必须实现 numberOfRowsInSection 方法。在这里，只需返回 listData 数组中的项目数，即视图加载时填充的数组。

```
- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section
{
    return [self.listData count];
}
```

真正的奇迹发生在 cellForRowAtIndexPath 方法中。该方法会被调用 numberOfRowsInSection 返回的次数。在代码中，你创建一个新单元格，获取 listData 数组中正确位置的数据，然后返回你创建的单元格，它将被添加到表中：

```
- (UITableViewCell *)tableView:(UITableView *)tableView
cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    static NSString *cellIdentifier = @"Cell";

    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:cellIdentifier];
    if (cell == nil) {
        cell = [[UITableViewCell alloc] initWithStyle:UITableViewCellStyleDefault
        reuseIdentifier:cellIdentifier];
    }

    // Configure the cell...
    NSUInteger row = [indexPath row];
    cell.textLabel.text = [listData objectAtIndex:row];

    return cell;
}
```

## 详情

接下来你需要创建的类是 DetailViewController。这是驱动在选择团队名称时显示详细信息的代码。

```
#import <UIKit/UIKit.h>

@interface DetailViewController : UITableViewController

@property (nonatomic, retain) NSString *data;
@property(nonatomic, retain) NSArray *listData;

@end
```

此逻辑与你刚才为名单视图实现的非常相似，但你添加了一个名为 data 的新字符串，它保存了你想要获取其名单的团队的字符串值。此字符串被传入此视图，允许你过滤显示哪个名单。你需要以与名单视图完全相同的方式实现 numberOfRowsInSection 和 cellForRowAtIndexPath 两个方法。

你可以看到 viewDidLoad 代码非常相似，但你获取 data 字符串，将其编码为 URL 使用，然后将其追加到用于过滤要获取哪个团队名单的 URL：

```
- (void)viewDidLoad
{
    [super viewDidLoad];

    // build our URL to get the data from
    NSString* url = @"http://derbyworks.gravityworksdesign.com/DerbyNamesService.svc/
    DerbyNames?filter=league%20eq%20'";
    NSString* escapedUrlString = [data stringByAddingPercentEscapesUsingEncoding:
    NSASCIIStringEncoding];
    NSString* urlToGetData = [NSString stringWithFormat:@"%@%@",
    url,escapedUrlString];

    // get the data
    NSMutableArray *array = [[NSMutableArray alloc] init];
    NSError *error = nil;
    NSURL *derbyService = [NSURL URLWithString: urlToGetData];
    NSData *rosterData = [NSData dataWithContentsOfURL:derbyService];
    NSDictionary *derbyNames = [NSJSONSerialization JSONObjectWithData:rosterData
    options:NSJSONReadingMutableLeaves error:&error];

    // process the data
    NSArray* derbyNameDetail = [derbyNames objectForKey:@"d"];
    for (NSDictionary* derbyItem in derbyNameDetail) {
        NSString *name = [derbyItem objectForKey:@"Name"];
        NSString *league = [derbyItem objectForKey:@"League"];
        NSString *number = [derbyItem objectForKey:@"Number"];
        NSLog(@"%@ %@ %@", name, league, number);
        [array addObject:name];
    }

    // return the data
    self.listData = array;
}
```

## 联赛和团队名称

列出所有团队名称与你刚才创建的用于显示名单和详细信息的代码非常相似。首先创建一个名为 LeagueTableViewController 的新类：

```
#import <UIKit/UIKit.h>
@interface LeagueTableViewController : UITableViewController
@property(nonatomic, retain) NSArray *listData;
@end
```

viewDidLoad 方法看起来会非常相似，但请注意你这次使用的 URL，它与之前的 URL 不同。此 URL 返回包含团队名称的 JSON 字符串。

```
- (void)viewDidLoad
{
    [super viewDidLoad];

    NSMutableArray *array = [[NSMutableArray alloc] init];

    // go out to the service and get the data
    NSError *error = nil;
    NSURL *derbyURL = [NSURL URLWithString:
        @"http://derbynames.gravityworkdesign.com/
        DerbyNamesService.svc/Leagues"];
    NSData *data = [NSData dataWithContentsOfURL:derbyURL];

    // Use native functions to parse the JSON
    NSDictionary *derbyNames = [NSJSONSerialization
        JSONObjectWithData:data options:NSJSONReadingMutableLeaves
        error:&error];

    // loop through the derby objects returned only add the name object to the array
    NSArray *derbyNameDetail = [derbyNames objectForKey:@"d"];
    for (NSDictionary* derbyItem in derbyNameDetail) {
        NSString *name = [derbyItem objectForKey:@"LeagueName"];
        NSLog(@"%@", name);
        [array addObject:name];
    }
    self.listData = array;
}
```

此视图中新增的是选择行的功能。当选择行时，将打开一个包含该碰碰车队团队成员列表的新视图。要实现此功能，你首先需要实现 didSelectRowAtIndexPath 方法。在你的方法中，获取单元格，然后调用 performSegueWithIdentifier 方法。

```
- (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)
indexPath
{
    UITableViewCell *cell = [tableView cellForRowAtIndexPath:indexPath];
    [self performSegueWithIdentifier:@"Details" sender:cell];
}
```

用户选择表格行后，你需要将用户触摸的单元格中的数据传递到详细信息视图，该视图将显示该特定团队的名单。performSegueWithIdentifier 方法是实际为你切换视图的代码。在此示例中，你正在遵循名为 Details 的 segue。在执行转移之前，你将 segue 的目标控制器设置为新的 DetailViewController，并将详细信息视图的 data 属性设置为单元格的内容，即你想要查看其名单的碰碰车队团队名称。

