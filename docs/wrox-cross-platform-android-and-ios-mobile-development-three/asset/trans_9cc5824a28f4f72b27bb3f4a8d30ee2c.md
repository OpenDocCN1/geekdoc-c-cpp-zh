

## 使用 CoreLocation

CoreLocation 的主要类如图 7-4 所示。

![](img/8f0825854326e68f873b72966000c7ec_174_0.png)

### 图 7-4

CLLocationManager 是负责与硬件交互的类，需要 CLLocationManagerDelegate 的子类来接收来自它的“事件”。

iPhone SDK 中的委托类和方法与 .NET 中的事件处理程序执行类似的功能。委托子类实现某些方法，然后将其分配给负责与硬件交互的框架类。当硬件中有数据可用时，会在你的子类上调用委托方法，你的应用程序可以做出响应。

检索位置信息需要一些时间（可能是几秒钟），因此使用委托类允许你的 FinishedLaunching“启动代码”调用 StartUpdatingLocation() 然后继续运行，知道当数据可用时，会为你调用委托方法来处理它。

### 确定设备位置

本章的第一个示例使用 CLLocationManager 和自定义委托类来构建一个应用程序，该应用程序在屏幕上显示纬度、经度、方向和最近的地址。CoreLocation 没有任何可视化类，因此要开始使用它，你需要使用 Interface Builder 创建一些常规按钮和标签。在 MonoDevelop 中创建一个名为 Mapping01 的新 MonoTouch iPhone 应用程序，并将控件拖动到窗口上，如图 7-5 所示（确保将出口链接到正确的控件）。

![](img/8f0825854326e68f873b72966000c7ec_175_0.png)

### 图 7-5

在 Interface Builder 中构建 MainWindow.xib 后，需要将清单 7-1 中的代码添加到 Main.cs。

首先显示自定义子类 MyLocationManagerDelegate。它通过重写的 UpdatedLocation 和 UpdatedHeading 方法接收更新数据的通知，并使用 UILabel 控件显示数据。每个方法然后告诉 CLLocationManager 使用 StopUpdatingLocation() 和 StopUpdatingHeading() 方法不要再发送任何通知。

Failed 方法将 NSError.Code 与 CLError 枚举进行比较以决定采取什么措施。如果值为 Denied，则应始终停止位置管理器尝试进一步更新，但其他错误可以忽略，因为操作系统将继续尝试获取读数。

### 清单 7-1：CLLocationManagerDelegate 子类 (Mapping01/Main.cs)

```
private class MyLocationManagerDelegate: CLLocationManagerDelegate
{
    private AppDelegate app;
    public MyLocationManagerDelegate (AppDelegate appd):base()
    {
        app = appd;
    }
    public override void UpdatedLocation (CLLocationManager locationMgr,
                                    CLLocation newLocation, CLLocation oldLocation)
    {
        app.LocationLabel.Text = newLocation.Coordinate.Latitude
            + ", " + newLocation.Coordinate.Longitude;
        app.AccuracyLabel.Text = newLocation.HorizontalAccuracy.ToString();
        app.TimestampLabel.Text = newLocation.Timestamp.ToString();
        locationMgr.StopUpdatingLocation(); // stop updating after the first time
        app.ActivityIndicator.StopAnimating();
        app.AddressButton.Hidden = false;
    }
    public override void UpdatedHeading (CLLocationManager locationMgr, CLHeading h)
    {
        app.HeadingLabel.Text = h.TrueHeading.ToString();
        locationMgr.StopUpdatingHeading();
        app.ActivityIndicator2.StopAnimating();
    }
    public override void Failed (CLLocationManager locationMgr, NSError e)
    {
        switch (e.Code)
        {
        case (int)CLError.LocationUnknown:
            app.LocationLabel.Text = "Failed to get location, still trying";
            break;
        case (int)CLError.Denied:
            locationMgr.StopUpdatingHeading ();
            app.ActivityIndicator.StopAnimating ();
            app.LocationLabel.Text = "Access to location denied. Stop trying.";
            break;
        case (int)CLError.Network:
            app.LocationLabel.Text = "Failed to get location, still trying";
            break;
        case (int)CLError.HeadingFailure:
            app.LocationLabel.Text =
                "Heading could not be determined (magnetic interference)";
            break;
        }
    }
}
```

这个委托类如果不分配给 CLLocationManager 并调用 StartUpdatingLocation() 和 StartUpdatingHeading() 方法，则无法工作。清单 7-2 显示了如何执行此操作——在 //TODO: 注释指示的位置上方添加委托代码。

### 清单 7-2：显示设备位置 (Mapping01/Main.cs)

```
public partial class AppDelegate : UIApplicationDelegate
{
 public override void OnActivated (UIApplication application) {}
 CLLocationManager locationMgr;
 public override bool FinishedLaunching (UIApplication a, NSDictionary o)
 {
 locationMgr= new CLLocationManager();
 locationMgr.Delegate = new MyLocationManagerDelegate(this);

 WhereButton.TouchUpInside += delegate
 { // latitude,longitude
 if (locationMgr.LocationServicesEnabled)
 {
 ActivityIndicator.Hidden = false;
 ActivityIndicator.StartAnimating();
 locationMgr.StartUpdatingLocation();
 }
 else ShowAlert ("Not Supported","LocationServicesEnabled=false");
 };
 HeadingButton.TouchUpInside += delegate
 { // compass direction
 if (locationMgr.HeadingAvailable)
 {
 ActivityIndicator2.Hidden = false;
 ActivityIndicator2.StartAnimating();
 locationMgr.StartUpdatingHeading();
 }
 else ShowAlert ("Not Supported", "HeadingAvailable==false");
 };
 window.MakeKeyAndVisible ();
 return true;
 }

 private void ShowAlert (string title, string message)
 {
 using (var alert = new UIAlertView(title,
 message, null, "OK", null))
 { alert.Show(); }
 }
 //TODO: Delegate implementation go here
}
```

WhereButton.TouchUpInside 委托首先检查是否打开了位置服务，然后调用 StartUpdatingLocation。HeadingButton.TouchUpInside 为指南针执行类似的工作。两者都要求 CLLocationManager 变量在 AppDelegate 级别声明。当设备计算出该信息时，会在委托类上调用 Updated 方法，然后将其显示在屏幕上。

运行应用程序应该在几秒钟后显示位置和方向（模拟器会说它在 Cupertino！）。

### 反向地理编码

使用 CoreLocation 确定纬度和经度后，可以使用 MapKit 的反向地理编码功能确定“真实”地址。所需的类如图 7-6 所示。

对 Main.cs 进行以下更改（以及确保 Interface Builder 中有 AddressLabel）。首先，必须添加 MapKit 命名空间：

```
using MonoTouch.MapKit;
```

然后在 AppDelegate 类中声明一个实例变量：

```
MKReverseGeocoder geocoder;
```

在 FinishedLaunching 方法中添加以下代码：

```
AddressButton.TouchUpInside += delegate
{ // reverse geocode
    geocoder = new MKReverseGeocoder (locationMgr.Location.Coordinate);
    geocoder.Delegate = new MyGeocoderDelegate (this);
    geocoder.Start ();
};
```

并在 AppDelegate 内声明此委托子类：

```
private class MyGeocoderDelegate : MKReverseGeocoderDelegate
{
    AppDelegate app;
    public MyGeocoderDelegate (AppDelegate appd)
    {
        app = appd;
    }
    public override void FoundWithPlacemark
    (MKReverseGeocoder geocoder, MKPlacemark place)
    {
        app.AddressLabel.Text = place.SubThoroughfare + " "
        + place.Thoroughfare+ " " + place.Locality + " "
        + place.AdministrativeArea + " " + place.Country;
    }
    public override void FailedWithError (MKReverseGeocoder geocoder, NSError e)
    {
        app.AddressLabel.Text = "Geocode error: " + e.LocalizedDescription;
    }
}
```

![](img/8f0825854326e68f873b72966000c7ec_178_0.png)

当触摸 AddressButton 时，它会调用 MKReverseGeocoder 的 Start() 方法，该方法启动一个 Web 服务请求来反向地理编码纬度/经度。Web 服务由框架管理，并使用 Google Maps 数据来确定地址。当 Web 服务返回时，它会调用 FoundWithPlacemark 委托方法，该方法在屏幕上显示信息。

![](img/8f0825854326e68f873b72966000c7ec_179_0.png)

### 跟踪设备移动

CoreLocation 不仅提供单个位置读数——它可以配置为在设备移动时持续向应用程序提供位置更新流。你可以通过在 CLLocationManager 上设置以下属性来影响这些更新的频率：

- DistanceFilter：设备在生成更新位置事件之前必须移动的米数。默认值是接收所有事件的通知。
- HeadingFilter：设备在生成更新的指南针读数之前需要转动的度数。默认值是接收所有事件的通知。
- DesiredAccuracy：应用程序需要的位置数据的准确性级别。如果你只是试图确定用户的城市或国家，则 ThreeKilometers 应该足够；如果你试图确定街道地址，则需要最佳可用精度。默认值是要求最佳可用精度，否则使用以下枚举选择一个值：

```
enum CLLocationAccuracy
{
    Best = -1
    , NearestTenMeters = 10
    , HundredMeters = 100
    , Kilometer = 1000
    , ThreeKilometers = 3000
}
```

MyLocationManagerDelegate 和 MyGeocoderDelegate 之所以作为 AppDelegate 类中的“嵌套类型”实现，是有充分理由的。因为在 Interface Builder 中创建的按钮和标签在 MainWindow.xib.designer.cs 中由 MonoTouch 自动生成引用，作为私有属性，定义在 AppDelegate 外部的类无法访问它们。嵌套类可以访问其包含类的私有属性（例如 app.LocationLabel 和 app.AddressLabel），这就是为什么 MonoTouch 中的委托子类通常声明在使用它们的类内部。

