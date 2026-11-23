

标注（或气泡）是通过调用 Map.AddAnnotationObject() 添加的。Map.GetViewForAnnotation 通常在随后被调用——每当标注在地图上变为可见时都会执行，以便获取相关的 View 对象，从而将标注放置在其中。以下是 GetViewForAnnotation 方法的一些重要特性，供您审阅：

- 第 1 行如果 annotation 参数的类型是 MKUserLocation，则立即返回。这是因为该方法会为添加到地图的每个标注调用，包括当前位置标记，而您不希望对其进行自定义。
- 第 2 行将 annotation 参数转换为 MKAnnotation 的子类。这一点很重要，因为参数的类型是 NSObject，不允许您访问自定义大头针所需的任何 MKAnnotation 属性。
- 第 3 行创建 MKPinAnnotationView 的新实例，并传递 MyAnnotation 类以提供气泡文本和位置信息。第二个参数 "mypin" 用于重用对象以节省内存，本章后面将详细讨论。
- AnimatesDrop 决定大头针是从屏幕顶部“掉落”到地图上，还是直接就地出现。
- CanShowCallout 决定触摸大头针时是否显示气泡。如果此值为 false，即使已创建气泡，也不会显示。
- 第 8 行返回 MKPinAnnotationView 以添加到 MKMapView。

图 7-13 中的完成应用程序显示了带有已显示气泡的标注。

![](img/8b5a616556444d23bb432b7d662a9d57_190_0.png)

## 图 7-13

> > Objective-C 没有与 .NET 相同的事件概念，这就是 iPhone SDK 使用委托类模式的原因，以提供一种机制将代码“回调”到您的代码中。委托模式在本章中已多次用于 CoreLocation 功能。
> > MonoTouch 的早期版本也要求 MKMapKit 使用 MKMapViewDelegate 的子类来处理 GetViewForAnnotation 和 RegionDidChange 等方法；然而，这种模式对 C# 程序员来说很陌生。MonoTouch 团队正在逐渐通过公开 .NET 事件和属性来替代委托类，使 Objective-C API 更像 .NET。
> > 结果就是本示例中的 GetViewForAnnotation 委托——使用起来更加简单，因为不需要额外的类。MKMapView.Delegate = MKMapViewDelegate 子类方法仍然有效，但相比于更简洁的 C# 语法，没有任何优势。
> > 随着时间推移，iPhone SDK 中使用委托的其他领域很可能会在 MonoTouch 中通过添加 C# 事件而得到类似的“改进”。

## 缩放级别

前面代码中设置 `Region` 使用 `MKCoordinateSpan` 结构，相当于设置“缩放级别”。传递给 `MKCoordinateSpan` 的单位是 *纬度和经度的度数* —— 在赤道附近，纬度或经一度约为 111 千米/70 英里。当您接近两极时，经度度数会汇聚，它们之间的距离减小，而纬度度数之间的距离基本保持不变。您不会为屏幕计算确切的正确宽高比，因为地图控件会自动尝试容纳您请求的跨度，并将其匹配到最接近的可用“实际”缩放级别。例如，清单 7-5 中的代码使用 `MKCoordinateSpanMake(0.5, 0.5)`；但是，在地图绘制后查询 `Map.Region.Span.LatitudeDelta` 和 `LongitudeDelta` 显示实际值为 0.88447、0.87890。这大约是 95 千米/61 英里的可见地形，与您在屏幕上看到的非常接近。

换一种方式来看，流行的基于 Web 的映射工具通常将其“最缩小”显示视为级别 1，并且每缩放一级就将视口大小 *减半*。表 7-3 显示了这些级别与您可以传递给 `MKCoordinateSpan` 的度数之间的粗略比较——请注意，级别 13 与前面描述的地图分辨率 (0.5, 0.5) 非常接近。

| 缩放级别 | 度数 | 缩放级别 | 度数 |
| :--- | :--- | :--- | :--- |
| 1 | 360（世界） | 10 | 0.70313 |
| 2 | 180 | 11 | 0.35156（城市） |
| 3 | 90 | 12 | 0.17578 |
| 4 | 45（国家） | 13 | 0.08789 |
| 5 | 22.5 | 14 | 0.04395 |
| 6 | 11.25 | 15 | 0.02197（郊区） |
| 7 | 5.625（州） | 16 | 0.01099 |
| 8 | 2.8125 | 17 | 0.00549 |
| 9 | 1.40625 | 18 | 0.00275（街道） |

图 7-14 显示了使用这些参数的地图：(180, 180)、(10, 10)、(0.5, 0.5)、(0.02, 0.02) 和 (0.00275, 0.00275)。

![](img/8b5a616556444d23bb432b7d662a9d57_192_0.png)

## 图 7-14

您可以使用前面的表格选择适当的缩放级别来显示单个点，或者如果您有一组位置，可以计算适当的 Span。使用以下代码替换 CenterButton.TouchUpInside 委托，以计算包含地图上所有当前标注的适当 Span：

```
// Centering on a group of locations
CenterButton.TouchUpInside += delegate
{
    // expects at least one Annotation;
    var userWasVisible = Map.ShowUserLocation;
    Map.ShowUserLocation = false; // ignoring the blue blip
    // start with the widest possible viewport
    var tl = new MapKit.MKMapRect(0,-180,90,180); // top left
    var br = new CLLocationCoordinate2D(90,-180); // bottom right
    foreach (var an in Map.Annotations)
    {
        // narrow the viewport bit-by-bit
        tl.Longitude = Math.Min(tl.Longitude, an.Coordinate.Longitude);
        tl.Latitude = Math.Max(tl.Latitude, an.Coordinate.Latitude);
        br.Longitude = Math.Max(br.Longitude, an.Coordinate.Longitude);
        br.Latitude = Math.Min(br.Latitude, an.Coordinate.Latitude);
    }
    var center = new CLLocationCoordinate2D
    (
        // divide the range by two to get the center
        Latitude = tl.Latitude - (tl.Latitude - br.Latitude) * 0.5
        Longitude = tl.Longitude + (br.Longitude - tl.Longitude) * 0.5
    );
    var span = new MKCoordinateSpan
    (
        // calculate the span, with 20% margin so pins aren't on the edge
        LatitudeDelta = Math.Abs(tl.Latitude - br.Latitude) * 1.2
        LongitudeDelta = Math.Abs(br.Longitude - tl.Longitude) * 1.2
    );
    var region = new MKCoordinateRegion( Center : center, Span : span);
    region = Map.RegionThatFits(region); // adjusts zoom level too
    Map.SetRegion(region, true); // animated transition
    Map.ShowUserLocation = userWasVisible;
}
Mapping04aMain.cs
```

数学相当不言自明——最后，您计算出了一个中心点和由最外层标注界定的矩形（加上 20% 的缓冲，以免大头针被遮挡）。RegionThatFits 方法获取这些信息并对其进行调整，以返回适合地图视图的 Region，然后将其提供给 SetRegion，并附带参数以动画化更改后的视图。

> 用于查找适当缩放级别和边界框的算法灵感来自此网站上的 Objective-C 示例：http://codisalc.com/blog/zoom-mkmapview-to-fit-annotations

## 功能性标注

默认大头针气泡功能不够强大——在地图应用程序中，气泡文本的两侧有一个图标和一个展开按钮。在清单 7-7 标注 //TODO: 的位置添加清单 7-8 中的代码（不要忘记在 MonoTouch 解决方案中也包含 wrox.png 图像文件，并将其生成操作设置为 Content），以改善气泡的外观和功能。图像文件和完整代码位于章节下载文件夹 Mapping05 中。

```
LISTING 7-8: Setting accessory views (Mapping05Main.cs)
// Left callout image
UIImage img = UIImage.FromFile("wrox.png");
UIImageView imageView = new UIImageView();
imageView.Image = img;
pinView.LeftCalloutAccessoryView = imgView;
// Right callout button
UIButton rightCallout = UIButton.FromType(UIButtonType.DetailDisclosure);
rightCallout.Frame = new System.Drawing.RectangleF(250, 8, 25, 25);
rightCallout.TouchUpInside += delegate
{
    NSUrl url = new NSUrl("http://wrox.com/");
    UIApplication.SharedApplication.OpenUrl(url);
};
pinView.RightCalloutAccessoryView = rightCallout;
```

新气泡如图 7-15 所示。单击展开按钮将打开 Safari 并导航到 Wrox 网站！

![](img/8b5a616556444d23bb432b7d662a9d57_194_0.png)

在清单 7-8 的 rightCallout 声明中，显式创建了一个委托并将其附加到 TouchUpInside 方法以使其功能化。MKMapView 上还有一个名为 CalloutAccessoryControlTapped 的事件，当地图上的任何标注被触摸时，该事件会被调用，并通过单个事件提供类似的功能。

要测试 CalloutAccessoryControlTapped 事件，请将清单 7-8 中的 LeftCalloutAccessoryView 更改为 UIButton，而不是 UIImageView：

```
// left callout image
UIButton leftCallout = UIButton.FromType(UIButtonType.InfoLight);
pinView.LeftCalloutAccessoryView = leftCallout;
```

并将此事件处理程序添加到 MKMapView 实例中：

```
Map.AccessoryControlTapped += delegate
(object sender, MKMapViewAccessoryTappedEventArgs e)
{
    var tapped = e.View.Annotation as MyAnnotation;
    using (var alert = new UIAlertView(tapped.Title,
        tapped.Subtitle + " clicked", null, "OK", null))
    {
        alert.Show();
    }
}
```

结果如图 7-16 所示——您不需要为每个大头针添加 TouchUpInside 处理程序，而是可以在此单一方法中集中行为。使用 CalloutAccessoryControlTapped 的唯一限制是您指定的视图必须是 UIControl 的子类——这不包括 UIImage。

![](img/8b5a616556444d23bb432b7d662a9d57_194_1.png)

