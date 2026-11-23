

```
- (void)prepareForSegue:(UIStoryboardSegue *)segue sender:(id)sender
{
    if ([segue.identifier isEqualToString:@"Details"])
    {
        DetailViewController *detailView = segue.destinationViewController;
        UITableViewCell *dataCell = (UITableViewCell *)sender;
        [detailView setData:dataCell.textLabel.text];
    }
}
```

在将所有代码添加到你创建的新 View Controller 后，你需要返回 Storyboard 并按图 7-41 所示将它们关联。你可以使用在查看 storyboard 时位于屏幕右上角附近的 Identity Inspector 来完成此操作。将每个视图映射到创建的正确类。

有了这些逻辑后，你现在应该拥有一个使用 iOS 原生开发的可运行 Derby 应用。你的应用应该与图 7-42 类似。

![](img/a2ee65fa12dec630c30eee1873b57f84_251_0.png)

图 7-41：将类附加到视图

![](img/a2ee65fa12dec630c30eee1873b57f84_251_1.png)

图 7-42：完成的 Derby 应用程序

iOS 章节的这一部分介绍了如何使用 Xcode 和 Objective-C 创建原生 iOS 移动应用。Derby 应用示例涵盖了移动开发者在创建应用时会遇到的主要功能，例如创建 UI 和与外部数据服务通信。这一部分绝非全面介绍成为 iOS 开发者所需的一切，但它应该能指引你走上正确的道路。

## 其他有用的 iOS 知识

到目前为止的两个示例项目提供了创建 iOS 应用程序的基础，这些应用将访问 Web 服务并在屏幕上呈现收集的数据。我们绝非觉得已经涵盖了你可能需要开发解决方案的每一种可能情况，因此我们希望通过提供几个简短示例来结束本章，这些示例将在你探索 iOS 框架工作原理时为你提供帮助。

## 离线存储

即使你的应用程序使用 Web 服务来检索信息，也可能在某个时候需要将信息保存到设备上。根据数据的大小和类型，你有几种不同的选择。

## Plist

属性列表是存储设备上信息的最简单方式。在 Mac 世界中，许多应用程序使用 plist 格式来存储应用程序设置、应用程序信息，甚至序列化对象。不过，最好将这些文件中包含的数据保持简单和小巧。

以下示例查找存储在支持文件目录中、名为 example 的 plist 的路径。然后它将 plist 加载到字典对象中，并循环每次将 plist 中每个项目的内容写入调试控制台。

```
- (void)getValuesFromPlist
{
    // build the path to your plist
    NSString *path = [[NSBundle mainBundle] pathForResource:
    @"example" ofType:@"plist"];

    // load the plist into a dictionary
    NSDictionary *plistData = [[NSDictionary alloc] initWithContentsOfFile:path];

    // loop through each of the Items in the property list and log
    // (NSString *)item in plistData
    NSLog(@"Value=%@", item);
}
```

如果你想从 plist 中获取单个项目，代码非常相似。以下示例创建一个名为 outputSinglePlistValue 的函数，它接受你想要输出的项目名称 itemName。然后你只需使用 objectForKey 方法来获取返回的字典中特定键的值。

```
- (void)outputSinglePlistValue: (NSString*) itemName
{
    // build the path to your plist
    NSString *path = [[NSBundle mainBundle] pathForResource:
    @"example" ofType:@"plist"];

    // load the plist into a dictionary
    NSDictionary *plistData = [[NSDictionary alloc] initWithContentsOfFile:path];

    NSString *value = [plistData objectForKey:itemName];

    NSLog(@"Name=%@-Value=%@", itemName,value);
}
```

要写入 plist 文件，同样需要将 plist 加载到字典中，这次是可变字典，它将允许你进行更改。你可以使用 setValue 方法更改键的值，然后将 plist 数据库写入名为 example 的文件。

```
- (void)writeToPlist
{
    NSString *path = [[NSBundle mainBundle] pathForResource:
    @"example" ofType:@"plist"];

    NSMutableDictionary *plistData = [[NSMutableDictionary alloc]
    initWithContentsOfFile:path];

    [plistData setValue:@"Modified Value" forKey:@"Test1"];
    [plistData writeToFile:path atomically: YES];
}
```

## Core Data

如果你需要在设备上持久化的数据并非微不足道，也就是说数据量很大或比较复杂，那么 Core Data 是首选方案。Apple 将 Core Data 描述为“架构驱动的对象图管理和持久化框架”。Core Data 不是 ORM（对象关系映射器）。Core Data 是一个抽象对象实际数据存储的 API。Core Data 可以配置为将这些对象存储为 SQLite 数据库、plist、自定义数据或二进制文件。Core Data 学习曲线较陡，但如果你的应用将包含大量数据，深入了解它非常值得。

## GPS

移动设备的一大好处是 GPS 功能。一旦你克服了在 iOS 平台上学习基本功能的障碍，开始使用 GPS 功能会非常有趣。

GPS 功能位于 CoreLocation 框架中，该框架默认不会添加到新项目中。为此，你需要单击项目设置页面上的 Build Phases 选项卡，如图 7-43 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_254_0.png)

图 7-43 Build Phases 选项卡

进入 Build Phases 选项卡后，展开 Link Binary With Libraries 部分，然后单击 + 按钮。随后会提示你选择要添加的框架列表。选择 CoreLocation.framework，如图 7-44 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_254_1.png)

图 7-44：添加 CoreLocation 框架

在添加对 CoreLocation 框架的引用后，你现在可以开始使用 GPS 功能了。从 ViewController.h 文件开始。CLLocationManager 类会在位置更改时发送更新。这些更新是使用委托模式发送的，这意味着你的视图控制器需要实现 CLLocationManagerDelegate 协议。

```
@interface ViewController : UIViewController
<CLLocationManagerDelegate>
CLLocationManager *locationManager;
}
```

一旦你的头文件实现了正确的委托，你就可以在 ViewController.h 文件的 ViewDidLoad 方法中初始化位置管理器。初始化此类时，你可以控制接收更新的频率以及所需的准确度。

```
// GPS Example
locationManager = [[CLLocationManager alloc] init];
locationManager.delegate = self;
locationManager.distanceFilter = kCLDistanceFilterNone;
// get GPS Data with best accuracy
locationManager.desiredAccuracy = kCLLocationAccuracyBest;
[locationManager startUpdatingLocation];
```

你需要执行的最后一步是实现位置更改时调用的方法。在此方法中，你将从 iOS 发送的原始 GPS 数据转换为度、分、秒的常用格式，然后记录纬度和经度：

```
- (void)locationManager:(CLLocationManager *)manager
didUpdateToLocation:(CLLocation *)newLocation
fromLocation:(CLLocation *)oldLocation
{
// turn the raw lat info into degrees, minutes, seconds
int latDegrees = newLocation.coordinate.latitude;
double latDecimal = fabs(newLocation.coordinate.latitude - latDegrees);
int latMinutes = latDecimal * 60;
double latSeconds = latDecimal * 3600 - latMinutes * 60;

NSString *latitude = [NSString stringWithFormat:@"%d° %d' %.1f\"", latDegrees,
latMinutes, latSeconds];
NSLog(latitude);

// turn the raw long into degrees, minutes, seconds
int longDegrees = newLocation.coordinate.longitude;
double longDecimal = fabs(newLocation.coordinate.longitude - longDegrees);
int longMinutes = longDecimal * 60;
double longSeconds = longDecimal * 3600 - longMinutes * 60;
NSString *longitude = [NSString stringWithFormat:@"%d° %d' %.1f\"", longDegrees,
longMinutes, longSeconds];
NSLog(longitude);
}
```

