

应用程序设置、应用程序信息，甚至序列化对象。不过，最好保持这些文件中包含的数据简单。

不同的变量类型需要不同的函数来检索和获取 plist 设置。以下示例说明了在 MonoTouch 中检索并保存 plist 设置的不同方式：

```
var plist = NSUserDefaults.StandardUserDefaults;

// get plist item
string stringSetting = plist.StringForKey("*StringSetting*");
int intSetting = plist.IntForKey("*myIntKey*");
bool boolSetting = plist.BoolForKey("*myBoolKey*");

// save plist item
plist.SetString("string", "*StringSetting*");
plist.SetInt(1, "*IntSetting*");
plist.SetBool(true, "BoolSetting");

plist.Synchronize();
```

## Mono for Android 共享偏好设置

对于使用 Mono for Android 编写的应用，共享偏好设置是存储设备上信息的最简单方式。Android 框架允许将共享偏好设置限制为单个应用，甚至可以共享为全局可读/可写，这样如果你选择，所有应用都可以访问这些设置。

以下代码说明了保存和检索共享偏好设置：

```
// save shared preference item
ISharedPreferences saveSharedPreference = GetPreferences (FileCreationMode.Append);
ISharedPreferencesEditor editor = saveSharedPreference.Edit ();
editor.PutString ("StringSetting", "string");
editor.PutInt ("IntSetting", 1);
editor.PutBoolean ("BoolSetting", false);
editor.Commit ();

// get shared preference item
ISharedPreferences getSharedPreference = GetPreferences (FileCreationMode.Append);
string stringValue = getSharedPreference.GetString ("StringSetting",
    "*Default Value*");

int intSetting = getSharedPreference.GetInt ("IntSetting", 1);
bool boolSetting = getSharedPreference.GetBoolean ("BoolSetting", true);
```

## GPS

移动设备的一大好处是 GPS 功能。一旦你克服了学习 MonoTouch 和 Mono for Android 中基本功能的障碍，使用 GPS 功能将非常有趣。

## MonoTouch GPS

对于 MonoTouch，你可以在 MonoTouch.CoreLocation 命名空间中找到 GPS 功能。CLLocationManager 是你将用来获取 GPS 信息的类。为了保持与 MonoTouch 尝试匹配 Objective-C 方式的模式一致，MonoTouch 使用委托设计模式来处理位置更新。简而言之，MonoTouch 中的 GPS 只需：

- 实例化 CLLocationManager 对象。
- 配置 CLLocation 管理器上的设置，例如精度。
- 分配将处理位置更新的委托。

以下代码创建 CLLocationManager 对象，并指示它开始跟踪你的位置。你将位置管理器对象的委托分配给名为 LocationDelegate 的对象，这是一个自定义创建的类。

```
CLLocationManager locationManager = new CLLocationManager ();
locationManager.Delegate = new LocationDelegate ();
locationManager.StartUpdatingLocation ();
```

自定义创建的 LocationDelegate 对象派生自 CLLocationManagerDelegate，并在发生位置更新时处理它们。在此示例中，你只需将新位置写入控制台：

```
public class LocationDelegate : CLLocationManagerDelegate
{
    public LocationDelegate () : base()
    {
    }

    public override void UpdatedLocation (CLLocationManager manager, CLLocation
        newLocation, CLLocation oldLocation)
    {
        Console.WriteLine(newLocation.Speed.ToString () + " meters/s");
        Console.WriteLine(newLocation.Coordinate.Longitude.ToString () + " * ");
        Console.WriteLine(newLocation.Coordinate.Latitude.ToString () + " * ");
        Console.WriteLine(newLocation.Altitude.ToString () + " meters");
    }
}
```

## Mono for Android GPS

Mono for Android 提供了一个名为 ILocationListener 的接口，位于 Android.Locations 命名空间中，它允许从设备收集 GPS 信息：

```
public class MonoForAndroidOther : Activity, ILocationListener
```

在查看代码之前，重要的是要注意，你必须确保你的应用拥有获取所需 GPS 信息级别的权限。图 12-33 显示了一个同时设置了 ACCESS_COARSE_LOCATION 和 ACCESS_FINE_LOCATION 权限的 Mono for Android 应用。

设置正确的权限后，你需要在活动首次启动时创建一个新的 LocationManager 对象。此对象管理从操作系统发送到你的应用的位置数据的各个方面。你可以在 LocationManager 上设置一个 Criteria 对象（其中包含 Accuracy 等设置），以便对从操作系统发送的数据进行精细控制。RequestLocationUpdates 函数允许开发人员设置 GPS 数据发送到你的应用的频率，这有助于节省电池寿命。

![](img/a2ee65fa12dec630c30eee1873b57f84_406_0.png)

图 12-33：Android 位置权限

以下代码示例创建一个没有精度要求的新 LocationManager。如果存在，还会检索最后一个位置并将其写入控制台。

```
LocationManager locationManager =
    (LocationManager)GetSystemService(LocationService);

var criteria = new Criteria() { Accuracy = Accuracy.NoRequirement };
string bestProvider = locationManager.GetBestProvider(criteria, true);

Location lastLocation = locationManager.GetLastKnownLocation(bestProvider);

if (lastLocation != null)
{
    Console.WriteLine("Last location, lat: {0}, long: {1}", lastLocation.Latitude,
        lastLocation.Longitude);
}

locationManager.RequestLocationUpdates(bestProvider, 5000, 2, this);
```

实现 ILocationListener 时，OnLocationChanged 事件是必需的。当位置发生变化时，会触发此事件。在以下示例中，纬度和经度将写入控制台：

```
void ILocationListener.OnLocationChanged (Location location)
{
    Console.WriteLine("Location updated, lat: {0}, long: {1}",
        location.Latitude, location.Longitude);
}
```

## 摘要

本章花费了大量时间来描述 MonoTouch 和 Mono for Android 平台。阅读本章后，你应该能够安装开发工具，并开始开发和调试你的第一个 MonoTouch 和 Mono for Android 应用。每个开发平台都有其利弊。如本章所讨论的，使用 MonoTouch 和 Mono for Android 创建移动应用的主要缺点是它们是第三方商业产品，这可能会让你等待标准设备 SDK 的更新，如果公司倒闭，你也将无计可施。

如果你对 .NET 和 C# 有良好的工作理解，在 MonoTouch 和 Mono for Android 中创建移动应用可能是一个可行的选择。如果你或你的团队已经具备这种理解，你可能能够更快、更便宜地推出你的移动应用。然而，仅仅理解 .NET 是不够的。要开发 MonoTouch 和 Mono for Android 应用，要取得成功，需要对 iOS 和 Android 应用的关键组件有良好的工作知识。

## 索引

### 数字和符号

- 2DMatrix, 294
- 404 错误, 54–56
- 8 位 PNG 文件, 140
- @media 标记, 125–126
- %20, 39

### A

- ABAddress, 348
- 加速度计
- Android Derby 应用, 181–182
- PhoneGap, 340
- 智能手机设备支持, 35
- Titanium, 306–307
- Windows Phone 7 平台, 250–251
- Accentuer, 15
- AcceptHeaderResult, 74, 75
- 访问, Web 服务, 39–40
- 无障碍
- Android, 110
- BlackBerry, 111–112
- iOS, 111
- 移动浏览器, 113
- UI 设计, 94–96
- Web 无障碍倡议, 113
- 网站资源, 95
- Windows Phone 7 平台, 112
- 账户。另见 开发者账户
- 活动文件, 233
- 活动 (Android 组件), 173
- 活动, Mono for Android 应用, 361
- 活动指示器, 292
- 实际目标, 与感知目标相比, 93–94
- 自适应布局, 134–135
- 自适应移动网站, 120–140
- CMS 选项, 118–119
- 缺点, 120, 128
- 专用移动网站 vs., 140
- 定义, 118
- 固定宽度, 126, 139
- 流式, 126
- 完全响应式移动网站, 139
- 流式
- 媒体查询, 121–125
- 移动样式, 125–140
- 优点, 120
- 目标定位, 121–123
- 测试, 135–136
- 视口设置, 123–124
- 添加新项目对话框, 45, 46, 53, 59, 61, 64, 68, 69
- 添加引用对话框, 44, 45, 52, 68
- 通讯录, 349
- 可调字体大小, 95
- AdMob, 284
- Adobe Shadow, 142
- ADO.NET 实体数据模型模板, 59
- ADT 插件, 155–156
- 广告
- 动画, 107
- 应用描述, 28–29
- 应用市场, 26–32
- 特色应用, 27–28
- 应用内, 107
- 营销 vs., 25
- 应用零售销售, 30–31
- UI 设计, 107
- 用户设计, 29–30
- 预先编译, 344, 345
- 警告对话框, 293
- 警报。另见 通知
- Android Derby 应用, 175–176
- Titanium Derby 应用, 300
- 视觉, 95
- 所有媒体类型, 121

