
abstract void onLocationChanged(Location location)
abstract void onProviderDisabled(String provider)
abstract void onProviderEnabled(String provider)
abstract void onStatusChanged(String provider, int status, Bundle extras)

这些方法在以下各节中讨论。

## onLocationChanged()

应用最可能交互的方法是 onLocationChanged()。当有新位置可供应用使用时，会调用此方法。该方法的唯一参数是一个 Location 对象，其中包含位置的详细信息（纬度、经度、海拔等）。有时，这是应用需要从 LocationListener 实现的唯一方法。但是，应用需要为其他方法提供实现，以避免编译错误。这些实现可以留空（我喜欢添加注释，表明它们是为未来开发者故意留空的）。对于此应用，onLocationChanged() 方法只是获取传入的 Location 对象，并使用其数据填充 UI 视图（参见清单 2-1）。

## 清单 2-1：接收位置更新

```
@Override
public void onLocationChanged(Location location) {
    latitudeValue.setText(String.valueOf(location.getLatitude()));
    longitudeValue.setText(String.valueOf(location.getLongitude()));
    providerValue.setText(String.valueOf(location.getProvider()));
    accuracyValue.setText(String.valueOf(location.getAccuracy()));

    long timeToFix = SystemClock.uptimeMillis() - uptimeAtResume;
    timeToFixValue.setText(String.valueOf(timeToFix / 1000));

    findViewById(R.id.timeToFixUnits).setVisibility(View.VISIBLE);
    findViewById(R.id.accuracyUnits).setVisibility(View.VISIBLE);
}
```

## onProviderDisabled() 和 onProviderEnabled()

onProviderDisabled() 和 onProviderEnabled() 方法提供了一种方式，让应用在用户从位置设置菜单启用或禁用位置提供程序时收到通知。例如，假设用户当前正在运行一个应用，并决定通过按主页按钮并返回桌面将应用置于后台。之后，用户可以导航到设备设置并启用或禁用不同的位置提供程序。这些操作可能对应用有所帮助。如果用户启用了 GPS 提供程序，应用将能够获取更准确的设备位置信息。

onProviderDisabled() 和 onProviderEnabled() 方法是 Android 让应用知道提供程序状态何时更改的方式。每个方法都提供一个字符串参数，用于指定已启用或禁用的位置提供程序的名称。可以将 String 提供程序名称与 LocationManager 中的静态常量匹配，以确定哪个提供程序的状态发生了变化。这些方法与 LocationManager.getProviders() 配合使用效果良好，可用于最初注册当前启用的提供程序，并在调用 onProviderEnabled() 或 onProviderDisabled() 时，根据提供程序的启用或禁用动态添加或删除更多提供程序。

## onStatusChanged()

当提供程序离线或重新上线时，会调用 onStatusChanged() 方法。这与上一节中的场景不同，在上一节中，用户启用或禁用了提供程序。在此场景中，用户未更改位置设置；相反，实际提供程序的状态已更改。

此方法的参数是一个表示提供程序的字符串、一个表示当前状态的 int，以及一个包含可选数据的 Bundle。提供程序名称是传递给 onProviderEnabled() 和 onProviderDisabled() 的同一字符串。状态将是表 2-3 中列出的三个值之一。

| 值 | 状态 |
| :--- | :--- |
| LocationProvider.OUT_OF_SERVICE | LocationProvider 当前处于离线状态，并且可能在短期内不会重新上线。 |
| LocationProvider.TEMPORARILY_UNAVAILABLE | LocationProvider 当前处于离线状态，并应很快重新上线。 |
| LocationProvider.AVAILABLE | LocationProvider 当前处于在线状态。 |

Bundle 参数包含特定于提供程序的可选信息。例如，GPS 提供程序的 bundle 将包含用于生成位置更新的卫星数量。

## 获取 LocationManager 的引用

由于 LocationManager 是进入位置服务的入口，应用需要获取其引用。这是通过调用 Activity.getSystemService(LOCATION_SERVICE) 完成的。这通常在 Activity 的 onCreate() 方法中完成，因为在 Activity 生命周期内多次调用 LocationManager 是常见的。由于 onCreate() 方法是 activity 生命周期中首先被调用的方法，因此在此处获取 location manager 引用非常合适。对于本章中的示例应用，onCreate() 方法的其余部分用于获取将保存和呈现位置数据的 UI 视图的引用。清单 2-2 显示了 onCreate() 方法的实现。

## 清单 2-2：获取 LocationManager 的引用

```
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.current_location);

    locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);

    latitudeValue = (TextView) findViewById(R.id.latitudeValue);
    longitudeValue = (TextView) findViewById(R.id.longitudeValue);
    providerValue = (TextView) findViewById(R.id.providerValue);
    accuracyValue = (TextView) findViewById(R.id.accuracyValue);
    timeToFixValue = (TextView) findViewById(R.id.timeToFixValue);
    enabledProvidersValue = (TextView) findViewById(R.id.enabledProvidersValue);
}
```

清单 2-3 显示了将显示当前位置数据的 activity 的布局：
latitudeValue、longitudeValue、providerValue、accuracyValue、timeToFixValue 和 enabledProviderValue。

## 清单 2-3：CurrentLocationActivity 的布局

```
<?xml version='1.0' encoding='utf-8'?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

<TextView android:id="@+id/latitudeLabel"
    android:layout_height="wrap_content"
    android:layout_width="wrap_content"
    android:text="@string/latitudeLabel"
    android:layout_alignParentTop="true"
    android:layout_marginRight="4dip" />

<TextView android:id="@+id/latitudeValue"
    android:layout_height="wrap_content"
    android:layout_width="wrap_content"
    android:layout_alignTop="@id/latitudeLabel"
    android:layout_toRightOf="@id/latitudeLabel" />

<TextView android:id="@+id/longitudeLabel"
    android:layout_height="wrap_content"
    android:layout_width="wrap_content"
    android:text="@string/longitudeLabel"
    android:layout_below="@id/latitudeLabel"
    android:layout_marginRight="4dip" />

<TextView android:id="@+id/longitudeValue"
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:layout_alignTop="@id/longitudeLabel"
android:text="@string/accuracyLabel" />
<TextView android:id="@+id/providerLabel"
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:layout_alignRight="@id/providerLabel"
android:layout_toRightOf="@id/providerLabel" />
<TextView android:id="@+id/accuracyLabel"
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:text="@string/accuracyLabel"
android:layout_marginLeft="4dip" />
<TextView android:id="@+id/accuracyValue"
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:layout_alignTop="@id/accuracyLabel"
android:layout_toRightOf="@id/accuracyLabel" />
<TextView android:id="@+id/accuracyUnits"
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:text="@string/meters"
android:layout_alignTop="@id/accuracyValue"
android:layout_toRightOf="@id/accuracyValue" />
<TextView android:id="@+id/timeToFixLabel"
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:text="@string/timeToFixLabel"
android:layout_marginRight="4dip" />
<TextView android:id="@+id/timeToFixValue"
android:layout_height="wrap_content"
android:layout_width="wrap_content"
android:layout_alignTop="@id/timeToFixLabel"
android:layout_toRightOf="@id/timeToFixLabel" />
<TextView android:id="@+id/timeToFixUnits"
