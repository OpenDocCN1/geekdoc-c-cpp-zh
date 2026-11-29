
与第6章中UITableView重用表格单元格的方式相同；类似于Windows Presentation Foundation中的虚拟化列表控件)。

清单7-9中更新的GetViewForAnnotation代码展示了此工作原理。

```
LISTING 7-9: Reusable annotations in GetViewForAnnotation (Mapping05/Main.cs)

Map.GetViewForAnnotation = delegate
    (MKMapView mapView, NSObject annotation)
    {
    if (annotation is MKUserLocation) return null;     // line 1
    MyAnnotation ma = annotation as MyAnnotation;      // line 2
    var pinView=mapView.DequeueReusableAnnotation("mypin"); // line 3
    if (pinView == null)                               // line 4
    { // new object with same identifier, passing in the annotation
    pinView = new MKPinAnnotationView(ma, "mypin");    // line 5
    }
    else
    { // re-use MKPinAnnotationView with 'mypin' identifier
    pinView.Annotation = annotation;                   // line 7
    }
    pinView.AnimatesDrop = true;                       // line 8
    pinView.CanShowCallout = true;
    pinView.PinColor = ma.Color;
    return pinView;
    };
```

与之前的GetViewForAnnotation实现相比的更改如下：

- 第3行显示DequeueReusableAnnotation正在使用标识符"mypin"从MKMapView的未用对象队列中请求现有的MKPinAnnotationView。
- 第5行显示如果返回null（意味着没有可重用的对象）则创建新对象。重用标识符"mypin"被传递给新对象：这就是MKMapView在未用对象队列中区分不同视图类型的方式。
- 第7行显示将要显示的注释被分配给重用的视图对象。
- 第8、9和10行在视图返回到地图进行显示之前为其设置属性。

为遵循Apple的人机接口指南，大多数映射应用程序使用标准MKPinAnnotationView来放置标记，这意味着您可以使用单个重用标识符从队列中检索这些对象。如果您创建自己的MKAnnotationView子类，则应为每种不同类型的视图使用不同的reuseidentifier字符串，否则可能会得到意外结果。代码将检查注释的某个属性以确定需要哪种视图，然后在尝试创建对象之前使用正确的reuseidentifier调用DequeueReusableAnnotation。

## 使用地理编码功能

地理编码功能并非由任何内置框架直接提供，但它是位置感知型应用程序非常有用的功能。MonoTouch的一大优势是可以将大量现有的.NET代码和示例带到iPhone OS。

要实现地理编码示例，请创建一个新的MonoTouch iPhone应用程序Mapping06，并将清单7-10中的代码添加到新的C#文件Geocoder.cs中。

### 清单7-10：使用Google Maps API对地址进行地理编码 (Mapping06\Geocoder.cs)

![](img/8f0825854326e68f873b72966000c7ec_197_0.png)

```
/// <summary>
/// Documentation for the service
/// http://code.google.com/apis/maps/documentation/geocoding/
/// </summary>
public class Geocoder
{
    /// <summary>
    /// Sign up for a Google Maps key to pass in
    /// http://code.google.com/apis/maps/signup.html
    /// </summary>
    public Geocoder (string key)
    {
        _GoogleMapsKey = key;
    }
    private string _GoogleMapsKey = "";
    private string xmlString = "";
    public bool LocateGoogle(string query, out CLLocationCoordinate2D result)
    {
        string url = "http://maps.google.com/maps/geo?q={0}&output=xml&key="
            + _GoogleMapsKey;
        url = String.Format(url, query);
        XmlNode coords = null;
        result = new CLLocationCoordinate2D (0, 0);
        try
        {
            xmlString = GetUrl(url);
            XmlDocument xd = new XmlDocument();
            xd.LoadXml(xmlString);
            XmlNamespaceManager xnm = new XmlNamespaceManager (xd.NameTable);
            coords = xd.GetElementsByTagName("coordinates")[0];
        }
        catch { }
        string gl = "";
        if (coords != null)
        {
            string[] coordinateArray = coords.InnerText.Split(',');
            if (coordinateArray.Length > 2)
            {
                result = new CLLocationCoordinate2D
                (Convert.ToDouble(coordinateArray[1].ToString())
                , Convert.ToDouble(coordinateArray[0].ToString()));
                return true;
            }
        }
        return false;
    }
    private static string GetUrl(string url)
    {
        string result = string.Empty;
        System.Net.WebClient Client = new WebClient();
        using (Stream strm = Client.OpenRead(url))
        {
            StreamReader sr = new StreamReader(strm);
            result = sr.ReadToEnd();
        }
        return result;
    }
}
```

要构建用户界面，请使用Interface Builder将UISearchBar和MKMapView添加到MainWindow.xib（参见图7-17），并创建必要的outlet。

![](img/8f0825854326e68f873b72966000c7ec_198_0.png)

图7-17

与CLLocationManager一样，搜索栏需要一个委托子类来处理其生成的事件。清单7-11并非UISearchBarDelegate的完整实现，但它实现了启用地图搜索所需的行为。它使用自定义Geocoder（清单7-10）从Google的Web服务检索纬度/经度，并使用清单7-6中的MyAnnotation子类将位置添加到地图。一旦Geocoder类返回位置，您就将地图居中于该位置并添加注释来标记该位置。

```
LISTING 7-11: Basic UISearchBarDelegate (Mapping06/Main.cs)
public class MySearchBarDelegate : UISearchBarDelegate
{
    private AppDelegate app;
    private MyAnnotation lastResult;
    public MySearchBarDelegate (AppDelegate a)
    {
        app = a;
    }
    public override void SearchButtonClicked (UISearchBar searchBar)
    {
        var g = new Geocoder(GoogleMapsKey);
        CLLocationCoordinate2D location;
        if (g.LocateGoogle(searchBar.Text, out location))
        {
            if (lastResult != null)
            app.Map.RemoveAnnotation(lastResult);
            app.Map.SetCenterCoordinate(location,true);
            var pin = new MyAnnotation(
            location
            , searchBar.Text
            , location.Latitude + "," + location.Longitude
            );
            app.Map.AddAnnotationObject(pin);
            lastResult = pin;
        }
        else
        {
            using (var alert = new UIAlertView("Not found",
            "No match found for " + searchBar.Text, null, "OK", null))
            alert.Show();
        }
    }
}
```

将清单7-12键入Main.cs。请注意，您必须在http://code.google.com/apis/maps/signup.html注册Google Maps密钥才能使用此类。收到密钥后，将其粘贴到代码中的相应位置。

### 清单7-12：地理编码 (Mapping06\Main.cs)

```
public partial class AppDelegate : UIApplicationDelegate
{
    // This method is required in iPhoneOS 3.0
    public override void OnActivated (UIApplication application) {}
    // http://code.google.com/apis/maps/signup.html
    public static string GoogleMapsKey = "YOU_MUST_OBTAIN_A_KEY_TO_PASTE_HERE";
    public override bool FinishedLaunching (UIApplication a, NSDictionary o)
    {
        MapType.ValueChanged += delegate
        {
            if (MapType.SelectedSegment == 0)
                Map.MapType = MKMapType.Standard;
            else if (MapType.SelectedSegment == 1)
                Map.MapType = MKMapType.Satellite;
            else if (MapType.SelectedSegment == 2)
                Map.MapType = MKMapType.Hybrid;
        };
        Map.MapType = MonoTouch.MapKit.MKMapType.Standard; // Hybrid | Satellite
        Map.Region = new MKCoordinateRegion(
            new CLLocationCoordinate2D(37.331689, -122.030731)
            , new MKCoordinateSpan(0.5, 0.5));
        Map.GetViewForAnnotation = delegate
        (MKMapView mapView, NSObject annotation)
        {
            if (annotation is MKUserLocation) return null;
            var mapAnnotation = (MyAnnotation)annotation;
            var pinView = mapView.DequeueReusableAnnotation ("search");
            if (pinView == null)
            { // create new view
                pinView = new MKPinAnnotationView(mapAnnotation, "search");
            }
            else
            { // re-use view, with new annotation
                pinView.Annotation = annotation;
            }
            pinView.AnimatesDrop = true;
            pinView.PinColor = MKPinAnnotationColor.Red;
            pinView.CanShowCallout = true;
            return pinView;
        };
        Search.Delegate = new MySearchBarDelegate(this);
        window.MakeKeyAndVisible ();
        return true;
    }
    // MKAnnotation from Listing 7-6
    // SearchBarDelegate from Listing 7-11...
}
```
