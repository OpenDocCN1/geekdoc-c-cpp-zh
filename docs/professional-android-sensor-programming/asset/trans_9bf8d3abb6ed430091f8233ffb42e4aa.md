
```java
else
{
    onProviderDisabled(null);
}
else if (intent.hasExtra(LocationManager.KEY_PROXIMITY_ENTERING))
{
    Log.d(TAG, "Received KEY_PROXIMITY_ENTERING");
    if (intent.getBooleanExtra(LocationManager.KEY_PROXIMITY_ENTERING,
            false))
    {
        onEnteringProximity(context);
    }
    else
    {
        onExitingProximity(context);
    }
}
}
```

代码片段 LocationBroadcastReceiver.java

在清单 4-5 中，系统会检查 intent 是否包含 LocationManager.KEY_PROXIMITY_ENTERING 附加项。此附加项指示触发接近提醒的原因。接近提醒可能是因为设备进入目标区域，也可能是因为设备退出目标区域而触发。LocationManager.KEY_PROXIMITY_ENTERING 附加项的布尔值指示设备是进入还是离开定义的区域。

onEnteringProximity() 和 onExitingProximity() 的具体实现可在 ProximityAlertBroadcastReceiver 中找到。在这两种情况下，示例应用仅显示一条通知，以提醒用户已接收到接近提醒。这两个方法均在清单 4-6 中显示。

### 清单 4-6: ProximityAlertBroadcastReceiver

```java
public class ProximityAlertBroadcastReceiver extends LocationBroadcastReceiver
{
    private static final int NOTIFICATION_ID = 9999;

    @Override
    public void onEnteringProximity(Context context)
    {
        displayNotification(context, "Entering Proximity*");
    }

    @Override
    public void onExitingProximity(Context context)
    {
        displayNotification(context, "Exiting Proximity");
    }

    private void displayNotification(Context context, String message)
    {
        String systemService = Context.NOTIFICATION_SERVICE;
        NotificationManager notificationManager =
        (NotificationManager)context.getSystemService(systemService);

        PendingIntent pi =
        PendingIntent.getActivity(context, 0, new Intent(), 0);

        Notification notification =
        new Notification(R.drawable.icon,
        message,
        System.currentTimeMillis());

        notification.setLatestEventInfo(context, "GAST", "Proximity Alert", pi);
        notificationManager.notify(NOTIFICATION_ID, notification);
    }
}
```

当设备进入定义的位置以及退出该位置时，示例应用现在将显示一条通知。

## 接近提醒的局限性

迄今为止，本章已介绍了在 Android 中实现接近提醒的机制。尽管接近提醒可以是 Android 开发者工具箱中的有用工具，但了解使用它们的局限性和副作用非常重要。使用接近提醒可能会对电池寿命产生不利影响，并且可能需要额外的权限。

### 电池寿命

虽然 Android 的默认接近提醒实现可能使用简单，但就电池寿命而言，它也可能代价高昂。请注意，ProximityAlertActivity 和 GeocodeActivity 均不包含对 LocationManager.requestLocationUpdates() 的调用。回顾前几章，LocationManager.requestLocationUpdates() 的参数包括控制位置更新频率和所需位置提供程序的值。请记住，请求频繁的位置更新（尤其是使用 GPS 位置提供程序时）会消耗大量电池电量。默认接近实现不需要调用 LocationManager.requestLocationUpdates() 这一事实意味着，应用无法控制位置更新频率或将要使用的位置提供程序。在内部（至少在编写本书时是这样），Android 为每个设置的接近提醒设置了一个 LocationListener。每个接近提醒都会使用设备上的每个位置提供程序，并调用 LocationManager.requestLocationUpdates()，同时将最小距离和最小时间参数均设置为 1。这意味着，具有长过期时间的接近提醒会消耗大量电池电量，因为设备将频繁接收位置更新并持续使用 GPS 位置提供程序。虽然这对于过期时间短的接近提醒可能是可以接受的，但对于过期时间长的接近提醒则可能会出现问题。

### 权限

请记住，根据第 2 章，应用需要在清单中包含 android.permission.ACCESS_FINE_LOCATION 权限才能使用 GPS 提供程序。由于 Android 的接近提醒实现使用 GPS 提供程序，因此应用需要在其清单中包含此权限。如果不这样做，在调用 LocationManager.addProximityAlert() 方法时会抛出 SecurityException。

虽然这本身并非问题，但它并未为应用开发者提供太多灵活性。就 Android 中的权限而言，经验法则是尽可能限制所需权限的列表。使用默认接近提醒实现时，即使应用只需要粗粒度位置数据，也必须拥有 android.permission.ACCESS_FINE_LOCATION 权限。

## 更高效的接近提醒

由于默认接近提醒功能存在局限性，示例应用提供了用户可选择的替代实现。ProximityAlertActivity 屏幕提供单选按钮，允许用户在默认接近提醒实现和自定义实现（稍后将介绍）之间切换。自定义实现的理念是减少确定设备距离目标位置有多近所需的位置更新次数，并限制 GPS 位置提供程序处于活动状态的时间。通过显式调用 LocationManager.requestLocationUpdates()，应用可以更好地控制使用哪些位置提供程序以及接收位置更新的频率。

### ProximityAlertService

示例应用使用 ProximityAlertService 以比默认 Android 实现更高效的方式通知用户接近提醒。如预期，ProximityAlertService 扩展 Service 类并重写 onCreate() 和 onStart() 方法。如以下代码片段所示，onCreate() 方法非常简单，仅初始化一个 LocationManager 成员变量，该变量将提供对位置服务的访问：

```java
@Override
public void onCreate()
{
    super.onCreate();
    locationManager = (LocationManager) getSystemService(LOCATION_SERVICE);
}
```

代码片段 ProximityAlertService.java
