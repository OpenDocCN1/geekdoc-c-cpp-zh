

```java
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main);
    getLansingDerbyVixens();
}
```

在以下部分中，你正在加载 activity，并指示它运行你的 getLansingDerbyVixens 函数。

```java
public void getLansingDerbyVixens() {
    String requestURL = "http://derbynames.gravityworksd.com/DerbyNamesService.svc/DerbyNames?filter=League%20eq%20Lansing%20Derby%20Vixens";
    Log.i("DerbyData", "getSurvey-Starting");
    try {
        URL webRequest = new URL(requestURL);
        URLConnection tc = webRequest.openConnection();
        BufferedReader in = new BufferedReader(new InputStreamReader(tc.getInputStream()));
    }
    Log.i("DerbyData", "- before loading JSON");
    StringBuilder surveyJSON = new StringBuilder();
    String currentLine = "";
    while ((currentLine = in.readLine()) != null) {
        surveyJSON.append(currentLine);
    }
}
```

此函数向你的服务发送 Web 请求，获取响应的内容，并将其读取为字符串。因为你的服务返回 JSON，你可以使用 getDerbyDataFromJSON 函数将 JSON 字符串中的每个项目反序列化为 DerbyName 对象。

```java
if (surveyJSON != null) {
    Log.i("DerbyData", "getSurvey-Have data");
    ArrayList<DerbyName> derbyNames = getDerbyDataFromJSON(surveyJSON.toString());
}
```

接下来，你遍历返回的 ArrayList<DerbyName> 对象，并在日志中打印每个项目的属性。

```java
for (DerbyName item : derbyNames) {
    Log.i("DerbyData", String.format("Name=%s: Number=%s: League=%s", item.getName(), item.getNumber(), item.getLeague()));
}
catch (Exception e) {
    Log.e("DerbyData", "Error getting data " + e.getMessage());
}
Log.i("DerbyData", "finished");
}
```

这个函数将 JSON 字符串反序列化为 DerbyName 对象的 ArrayList。你遍历返回对象的内容，并将它们分配给 DerbyName 对象实例中的属性，然后将其添加到要返回到主函数的 ArrayList 中。

```java
public static ArrayList<DerbyName> getDerbyDataFromJSON(String surveyDerby) {
    ArrayList<DerbyName> tmpRtn = new ArrayList<DerbyName>();

    Log.i("DerbyData", "getDerbyDataFromJSON-Starting");

    try {
        JSONObject fullJsonObject = new JSONObject(surveyDerby);
        JSONArray jsonNames = fullJsonObject.getJSONArray("d");

        // loop through each json derby name
        for (int i = 0; i < jsonNames.length(); i++) {
            DerbyName derbyName = new DerbyName();

            JSONObject result = jsonNames.getJSONObject(i);

            derbyName.setDerbyNameId(result.getInt("DerbyNameId"));
            derbyName.setName(result.getString("Name"));
            derbyName.setNumber(result.getString("Number"));
            derbyName.setLeague(result.getString("League"));

            tmpRtn.add(derbyName);
        }
    } catch (JSONException e) {
        Log.e("DerbyData", "getDerbyDataFromJSON-Error converting JSON to Derby Name " + e.getMessage());
    }

    Log.i("DerbyData", "getDerbyDataFromJSON-Finished");

    // return
    return tmpRtn;
}
```

以下类是你创建的 DerbyName 对象，用于保存从 Web 服务获取的数据。你实际上创建了一个实体，对应服务中的单个项目。

```java
public class DerbyName {
    private int DerbyNameId;
    private String Name;
    private String Number;
    private String League;

    public int getDerbyNameId() {
        return DerbyNameId;
    }
    public void setDerbyNameId(int derbyNameId) {
        DerbyNameId = derbyNameId;
    }
    public String getName() {
        return Name;
    }
    public void setName(String name) {
        Name = name;
    }
    public String getNumber() {
        return Number;
    }
    public void setNumber(String number) {
        Number = number;
    }
    public String getLeague() {
        return League;
    }
    public void setLeague(String league) {
        League = league;
    }
}
```

## 通过 Web 进行的长时间运行任务

请注意，如果你打算通过任何 Web 请求下载大量数据，或者你处于高延迟情况下，你可能需要考虑使用 AsyncTask (http://developer.android.com/reference/android/os/AsyncTask.html) 在后台线程上处理长时间运行的任务。如果主线程挂起大约五秒钟，你可能会收到如图 6-23 所示的消息。

## GPS

以下函数连接到设备的 GPS（如果可用），并在超过设定阈值时显示纬度和经度的 toast：

```java
public class SensorsGPS extends Activity {
/** Called when the activity is first created. * /
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main);
    /* Use the LocationManager class to obtain GPS locations * /
    LocationManager locManager = (LocationManager) getSystemService(Context.
LOCATION_SERVICE);
    LocationListener locListener = new MyLocationListener();
    locManager.requestLocationUpdates(LocationManager.GPS_PROVIDER, 0, 0,
locListener);
}

/* Class My Location Listener */
public class MyLocationListener implements LocationListener
{
    @Override
    public void onLocationChanged(Location loc) {
        loc.getLatitude();
        loc.getLongitude();

        String Text = "My current location is " + "\nLatitude = " + loc.getLatitude()
        + "\nLongitude = " + loc.getLongitude();

        Toast.makeText(getApplicationContext(), Text, Toast.LENGTH_SHORT).show();
    }

    @Override
    public void onProviderDisabled(String provider)
    {
        Toast.makeText(getApplicationContext(), "GPS Disabled", Toast.LENGTH_SHORT).
        show();
    }

    @Override
    public void onProviderEnabled(String provider) {
        Toast.makeText(getApplicationContext(), "GPS Enabled", Toast.LENGTH_SHORT).
        show();
    }

    @Override
    public void onStatusChanged(String provider, int status, Bundle extras) {}
}
```

![](img/a2ee65fa12dec630c30eee1873b57f84_209_0.png)

图 6-23：服务超时时的常见错误

## 加速度计

为了跟踪 Android 设备的运动和位置，你将利用设备内置的加速度计，因为它监控设备的 x、y 和 z 轴。

以下是监控设备中加速度计的基本 Activity：

```java
public class SensorsAccel extends Activity {
    /** Called when the activity is first created. */
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        /* do this in onCreate */
        mSensorManager = (SensorManager) getSystemService(Context.SENSOR_SERVICE);
        mSensorManager.registerListener(mSensorListener, mSensorManager.
        getDefaultSensor(Sensor.TYPE_ACCELEROMETER), SensorManager.SENSOR_DELAY_NORMAL);
        mAccel = 0.00f;
        mAccelCurrent = SensorManager.GRAVITY_EARTH;
        mAccelLast = SensorManager.GRAVITY_EARTH;
    }

    private SensorManager mSensorManager;
    private float mAccel; // acceleration apart from gravity
    private float mAccelCurrent; // current acceleration including gravity
    private float mAccelLast; // last acceleration including gravity

    private final SensorEventListener mSensorListener = new SensorEventListener() {
        public void onAccuracyChanged(Sensor sensor, int accuracy) {}

        @Override
        public void onSensorChanged(SensorEvent se) {
            float x = se.values[0];
            float y = se.values[1];
            float z = se.values[2];

            mAccelLast = mAccelCurrent;
            mAccelCurrent = (float) Math.sqrt((double) (x*x + y*y + z*z));
            float delta = mAccelCurrent - mAccelLast;
            mAccel = mAccel * 0.9f + delta; // perform low-cut filter
        }
    };

    @Override
    protected void onResume() {
        super.onResume();
        mSensorManager.registerListener(mSensorListener, mSensorManager.
        getDefaultSensor(Sensor.TYPE_ACCELEROMETER), SensorManager.SENSOR_DELAY_NORMAL);
    }

    @Override
    protected void onStop() {
        mSensorManager.unregisterListener(mSensorListener);
        super.onStop();
    }
}
```

## 摘要

本章概述了将 Android 作为框架的最佳理由。它介绍了如何配置开发环境，提供了在开发应用程序并连接到 Google Play 时的最佳实践的坚实示例，最后介绍了如何在 Android 中实现具有所有各自功能的 Derby 应用程序。

第 7 章将使用 iOS 堆栈涵盖这些相同主题，用于针对 iPhone、iPod touch 和 iPad 设备。请注意，开发将需要运行 OSX 的计算机。

