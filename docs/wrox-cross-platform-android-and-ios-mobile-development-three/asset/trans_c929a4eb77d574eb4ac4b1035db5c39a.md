

## 缩放级别

前面代码中设置的 `Region` 使用 `MKCoordinateSpan` 结构体，相当于设置“缩放级别”。传递给 `MKCoordinateSpan` 的单位是 *纬度和经度的度数* —— 在赤道附近，一度纬度或经度约为 111 千米/70 英里。当你接近两极时，经度度数会汇聚，它们之间的距离减小，而纬度度数之间的距离保持基本不变。你无需精确计算屏幕的正确宽高比，因为地图控件会自动尝试容纳你请求的跨度，并将其匹配到最接近的可用“实际”缩放级别。例如，清单 7-5 中的代码使用 `MKCoordinateSpan(0.5, 0.5)`；然而，在地图绘制后查询 `Map.Region.Span.LatitudeDelta` 和 `LongitudeDelta` 显示实际值为 `0.88447, 0.87890`。这大约是 95 千米/61 英里的可见地形，与屏幕上看到的非常接近。

换个角度看，流行的基于 Web 的映射工具通常将其“最缩小”显示视为级别 1，并且每缩放一级就 *将视口大小减半*。表 7-3 显示了这些级别与可传递给 `MKCoordinateSpan` 的度数的大致对比 —— 注意级别 13 与前面描述的地图分辨率 (0.5, 0.5) 非常接近。

| 缩放级别 | 度数 | 缩放级别 | 度数 |
| :--- | :--- | :--- | :--- |
| 1 | 360 (世界) | 10 | 0.70313 |
| 2 | 180 | 11 | 0.35156 (城市) |
| 3 | 90 | 12 | 0.17578 |
| 4 | 45 (国家) | 13 | 0.08789 |
| 5 | 22.5 | 14 | 0.04395 |
| 6 | 11.25 | 15 | 0.02197 (郊区) |
| 7 | 5.625 (州) | 16 | 0.01099 |
| 8 | 2.8125 | 17 | 0.00549 |
| 9 | 1.40625 | 18 | 0.00275 (街道) |

图 7-14 显示了使用这些参数的地图：(180, 180)、(10, 10)、(0.5, 0.5)、(0.02, 0.02) 和 (0.00275, 0.00275)。

## 图 7-14

![](img/8f0825854326e68f873b72966000c7ec_192_0.png)

你可以使用前面的表格选择合适的缩放级别来显示单个点，或者如果你有一组位置，可以计算合适的 Span。使用以下代码替换 CenterButton.TouchUpInside 委托，以计算包含地图上所有当前标注的合适 Span：

```
// Centering on a group of locations
CenterButton.TouchUpInside += delegate
{ // expects at least one Annotation
    var userWasVisible = Map.ShowsUserLocation;
    Map.ShowsUserLocation = false; // ignoring the blue blip
    // start with the widest possible viewport
    var tl = new CLLocationCoordinate2D(-90,180); // top left
    var br = new CLLocationCoordinate2D (90,-180); // bottom right
    foreach (var an in Map.Annotations)
    { // narrow the viewport bit-by-bit
tl.Longitude = Math.Min(tl.Longitude, an.Coordinate.Longitude);
tl.Latitude = Math.Max(tl.Latitude, an.Coordinate.Latitude);
br.Longitude = Math.Max(br.Longitude, an.Coordinate.Longitude);
br.Latitude = Math.Min(br.Latitude, an.Coordinate.Latitude);
}
var center = new CLLocationCoordinate2D
{ // divide the range by two to get the center
    Latitude = tl.Latitude - (tl.Latitude - br.Latitude) * 0.5
    , Longitude = tl.Longitude + (br.Longitude - tl.Longitude) * 0.5
};
var span = new MKCoordinateSpan
{ // calculate the span, with 20% margin so pins aren't on the edge
    LatitudeDelta = Math.Abs(tl.Latitude - br.Latitude) * 1.2
    , LongitudeDelta = Math.Abs(br.Longitude - tl.Longitude) * 1.2
};
var region = new MKCoordinateRegion { Center = center, Span = span};
region = Map.RegionThatFits (region); // adjusts zoom level too
Map.SetRegion (region, true); // animated transition
Map.ShowsUserLocation = userWasVisible;
};
```

数学相当直观 —— 最后你计算出一个中心点和由最外层标注界定的矩形（加上 20% 的缓冲，以免图钉被遮挡）。RegionThatFits 方法获取这些信息并对其进行调整，以返回适合地图视图的 Region，然后将其连同动画化更改视图的参数一起提供给 SetRegion。

> 用于查找合适缩放级别和边界框的算法灵感来自此网站上的 Objective-C 示例：
> http://codisllc.com/blog/zoom-mkmapview-to-fit-annotations

## 功能标注

默认的图钉气泡功能不够强大 —— 在地图应用中，气泡文本的两侧有一个图标和一个展开按钮。在清单 7-7 标注 //TODO: 的位置添加清单 7-8 中的代码（别忘了在 MonoTouch 解决方案中也包含 wrox.png 图像文件，并将其生成操作设置为 Content），以改善气泡的外观和功能。图像文件和完整代码位于章节下载文件夹 Mapping05 中。

## 清单 7-8：设置辅助视图 (Mapping05/Main.cs)

```
// Left callout image
UIImage img = UIImage.FromFile("wrox.png");
UIImageView imgView = new UIImageView();
imgView.Image = img;
pinView.LeftCalloutAccessoryView = imgView;
// Right callout button
UIButton rightCallout = UIButton.FromType(UIButtonType.DetailDisclosure);
rightCallout.Frame = new System.Drawing.RectangleF(250,8f,25f,25f);
rightCallout.TouchUpInside += delegate
{
    NSUrl url = new NSUrl("http://wrox.com/");
    UIApplication.SharedApplication.OpenUrl(url);
};
pinView.RightCalloutAccessoryView = rightCallout;
```

新的气泡如图 7-15 所示。单击展开按钮将打开 Safari 并导航到 Wrox 网站！

![](img/8f0825854326e68f873b72966000c7ec_194_0.png)

在清单 7-8 的 rightCallout 声明中，显式创建了一个委托并将其附加到 TouchUpInside 方法以使其功能化。MKMapView 上还有一个 CalloutAccessoryControlTapped 事件，当地图上任何标注被触摸时，该单一事件即可提供类似功能。

要测试 CalloutAccessoryControlTapped 事件，请将清单 7-8 中的 LeftCalloutAccessoryView 更改为 UIButton 而不是 UIImageView：

```
// Left callout image
UIButton leftCallout = UIButton.FromType(UIButtonType.InfoLight);
pinView.LeftCalloutAccessoryView = leftCallout;
```

并将此事件处理程序添加到 MKMapView 实例：

```
Map.AccessoryControlTapped += delegate
(object sender, MKMapViewAccessoryTappedEventArgs e)
{
    var tapped = e.View.Annotation as MyAnnotation;
    using (var alert = new UIAlertView (tapped.Title,
    tapped.Subtitle + " clicked", null, "OK", null))
    {
    alert.Show();
    }
}
```

结果如图 7-16 所示 —— 你无需为每个图钉添加 TouchUpInside 处理程序，而是可以在此单一方法中集中行为。使用 CalloutAccessoryControlTapped 的唯一限制是，你指定的视图必须是 UIControl 的子类 —— 这不包括 UIImage。

![](img/8f0825854326e68f873b72966000c7ec_194_1.png)

## 彩色标注

与 MKPinAnnotationView 关联的图钉颜色也可以通过对代码进行三处小更新来自定义。首先，使用以下代码向 MKAnnotation 子类添加 Color 属性：

```
public class MyAnnotation : MKAnnotation
{
    private MKPinAnnotationColor color;
    public override MKPinAnnotationColor Color
    {
        get { return color; }
    }
    public MyAnnotation (CLLocationCoordinate2D l, string t, string s,
        MKPinAnnotationColor c)
    {
        coordinate = l;
        title = t;
        subtitle = s;
        color = c;
    }
}
```

然后使用颜色值初始化示例图钉 —— 目前 MKPinAnnotationColor 枚举中仅支持三种颜色：Purple、Green 和 Red。

```
pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.2, -122.4)
    , "Annotation #1", "Purple pin", MKPinAnnotationColor.Purple));
pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.6, -122.2)
    , "Annotation #2", "Green pin", MKPinAnnotationColor.Green));
pins.Add(new MyAnnotation(new CLLocationCoordinate2D(37.4, -122.0)
    , "Annotation #3", "Red pin", MKPinAnnotationColor.Red));
```

最后，在 GetViewForAnnotation 委托中设置颜色，代码现在应在地图上显示三种不同颜色的图钉。

```
pinView.PinColor = mapAnnotation.Color;
```

## 性能更好的标注

前面的示例仅向地图添加了三个标注，因此不太可能导致内存压力或性能问题。但是，有些应用程序会使用几十个或几百个标注，在这种情况下，如果任何一时刻只有少数标注出现在屏幕上，你就不希望创建那么多视图。

MapKit 通过仅在需要标注出现在屏幕上时调用 Map.GetViewForAnnotation 来实现这一点。如果你的数据包含大量标注，可以安全地将它们全部添加到 MKMapView —— 它只会在需要时尝试呈现它们（即，它们的 Coordinate 落在当前 MKMapRegion 内）。在地图平移和缩放时，一些标注会移出视图，而其他标注会进入视图 —— MapKit 还提供了一种重用 MKPinAnnotationViews 的机制（在很大

