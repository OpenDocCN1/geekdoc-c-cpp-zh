

```
criteria.setAltitudeRequired(false);
criteria.setBearingRequired(false);
criteria.setCostAllowed(true);
criteria.setPowerRequirement(Criteria.POWER_LOW);
String provider = locationManager.getBestProvider(criteria, true);
Location location = locationManager.getLastKnownLocation(provider);
updateWithNewLocation(location);
}
```

- 2. 创建一个新的 LocationListener 实例变量，每当检测到位置变化时触发现有的 updateWithNewLocation 方法。

```
private final LocationListener locationListener = new LocationListener() {
 public void onLocationChanged(Location location) {
 updateWithNewLocation(location);
 }
 public void onProviderDisabled(String provider) {
 updateWithNewLocation(null);
 }
 public void onProviderEnabled(String provider) { }
 public void onStatusChanged(String provider, int status,
 Bundle extras) { }
};
```

- 3. 返回到 onCreate 并执行 requestLocationUpdates，传入新的 LocationListener 对象。它应每两秒监听一次位置变化，但仅在检测到移动超过 10 米时触发。

```
@Override
public void onCreate(Bundle savedInstanceState) {
 super.onCreate(savedInstanceState);
 setContentView(R.layout.main);
 LocationManager locationManager;
 String context = Context.LOCATION_SERVICE;
 locationManager = (LocationManager)getSystemService(context);
 Criteria criteria = new Criteria();
 criteria.setAccuracy(Criteria.ACCURACY_FINE);
 criteria.setAltitudeRequired(false);
 criteria.setBearingRequired(false);
 criteria.setCostAllowed(true);
 criteria.setPowerRequirement(Criteria.POWER_LOW);
 String provider = locationManager.getBestProvider(criteria, true);
 Location location =
 locationManager.getLastKnownLocation(provider);
 updateWithNewLocation(location);
 locationManager.requestLocationUpdates(provider, 2000, 10,
 locationListener);
}
```

如果运行应用程序并开始更改设备位置，将看到 TextView 相应更新。

本示例中的所有代码片段均属于第 8 章 "Where Am I?" 项目，可在 Wrox.com 上下载。

## 使用接近警报

当用户向特定位置移动或远离该位置时，让应用程序做出反应通常很有用。接近警报允许您的应用程序设置触发器，当用户移动到地理位置设定距离以内或以外时触发。

> 内部，Android 可能会根据您距离目标区域外边缘的远近使用不同的位置提供程序。这样，当基于您与目标区域界面的距离，警报不太可能触发时，可以最大限度地降低电量消耗和成本。

要为给定覆盖区域设置接近警报，请选择中心点（使用经度和纬度值）、该点周围的半径以及警报的过期超时。如果设备穿越该边界，无论是从外部移动到半径内，还是从内部移动到半径外，警报都将触发。

触发时，接近警报会触发 Intent，最常见的是广播 Intent。要指定要触发的 Intent，请使用 PendingIntent，这是一个将 Intent 包装成一种方法指针的类，如以下代码片段所示：

```
Intent intent = new Intent(MY_ACTION);
PendingIntent pendingIntent = PendingIntent.getBroadcast(this, -1, intent, 0);
```

以下示例设置一个永不过期的接近警报，当设备移动到其目标 10 米以内时触发：

```
private static String TREASURE_PROXIMITY_ALERT = "com.paad.treasurealert";

private void setProximityAlert() {
    String locService = Context.LOCATION_SERVICE;
    LocationManager locationManager;
    locationManager = (LocationManager)getSystemService(locService);

    double lat = 73.147536;
    double lng = 0.510638;
    float radius = 100f; // meters
    long expiration = -1; // do not expire

    Intent intent = new Intent(TREASURE_PROXIMITY_ALERT);
    PendingIntent proximityIntent = PendingIntent.getBroadcast(this, -1,
    intent, 0);
    locationManager.addProximityAlert(lat, lng, radius,
    expiration,
    proximityIntent);
}
```

当 LocationManager 检测到您已穿越半径边界——即您已从外部移动到指定接近半径内，或从内部移动到半径外——将触发封装的 Intent，并附加一个名为 LocationManager.KEY_PROXIMITY_ENTERING 的额外键，相应地设置为 true 或 false。

要处理接近警报，需要创建一个 BroadcastReceiver，如清单 8-3 所示。

## 清单 8-3：创建接近警报 BroadcastReceiver

```
public class ProximityIntentReceiver extends BroadcastReceiver {
@Override
public void onReceive(Context context, Intent intent) {
String key = LocationManager.KEY_PROXIMITY_ENTERING;
Boolean entering = intent.getBooleanExtra(key, false);
[ ... perform proximity alert actions ... ]
}
}
```

要开始监听接近警报，请注册您的接收器：

```
IntentFilter filter = new IntentFilter(TREASURE_PROXIMITY_ALERT);
registerReceiver(new ProximityIntentReceiver(), filter);
```

## 使用地理编码器

地理编码允许您在街道地址和经度/纬度地图坐标之间进行转换。这可以为基于位置的服务和基于地图的 Activity 中使用的位置和坐标提供可识别的上下文。

地理编码查找在服务器上完成，因此您的应用程序需要在清单中包含 Internet 使用权限，如下所示：

```
<uses-permission android:name="android.permission.INTERNET"/>
```

Geocoder 类提供对两个地理编码功能的访问：

- 正向地理编码 查找地址的纬度和经度
- 反向地理编码 查找给定纬度和经度的街道地址

这些调用的结果会通过区域设置（用于定义您通常的位置和语言）进行上下文化。以下代码片段显示如何在创建 Geocoder 时设置区域设置。如果您不指定区域设置，它将假设设备的默认值。

```
Geocoder geocoder = new Geocoder(getApplicationContext(), Locale.getDefault());
```

两个地理编码函数都返回 Address 对象列表。每个列表可以包含多个可能的结果，最多可达您在调用时指定的限制。

每个地址对象都填充了 Geocoder 能够解析的尽可能多的详细信息。这可以包括纬度、经度、电话号码，以及从国家到街道和门牌号的越来越细致的地址详细信息。

> Geocoder 查找是同步执行的，因此它们会阻塞调用线程。对于慢速数据连接，这可能导致强制关闭对话框。在大多数情况下，最好将这些查找移至 Service 或后台线程，如第 9 章所示。为了清晰和简洁，本章代码示例中的调用是在主应用程序线程上进行的。

### 反向地理编码

反向地理编码返回物理位置的街道地址，由纬度/经度对指定。它为基于位置的服务返回的位置提供可识别的上下文。

要执行反向查找，请将目标纬度和经度传递给 Geocoder 的 getFromLocation 方法。它将返回可能匹配地址的列表。如果 Geocoder 无法为指定坐标解析任何地址，它将返回 null。

## 清单 8-4：反向地理编码您的最后已知位置

可在 Wrox.com 上下载

```
location =
locationManager.getLastKnownLocation(LocationManager.GPS_PROVIDER);

double latitude = location.getLatitude();
double longitude = location.getLongitude();
List<Address> addresses = null;

Geocoder gc = new Geocoder(this, Locale.getDefault());
try {
addresses = gc.getFromLocation(latitude, longitude, 10);
} catch (IOException e) {
}
```

