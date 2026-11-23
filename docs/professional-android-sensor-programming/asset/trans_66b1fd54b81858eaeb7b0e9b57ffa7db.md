
使用GPS和气压计数值获取设备的当前海拔。当用户准备好计算相对海拔时，他们再次按下切换按钮。相对海拔使用GPS和气压计计算，并显示在屏幕上。

## 实现详情

清单9-1显示了DetermineAltitudeActivity使用的布局。该布局为将显示给用户的每个数据项都设有TextView，以及一个用于计算相对海拔的切换按钮。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_198_0.png)

### 清单9-1：DetermineAltitudeActivity布局

```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical" >

    <!-- GPS Altitude -->
    <TextView android:id="@+id/gpsAltitudeSectionHeading"
        style="@style/apptext"
        android:text="@string/gpsAltitudeLabel"
        android:layout_alignParentTop="true" />

    <TextView android:id="@+id/gpsAltitudeSectionDivider"
        style="@style/line_separator"
        android:layout_below="@id/gpsAltitudeSectionHeading" />

    <TextView android:id="@+id/gpsAltitudeLabel"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/gpsAltitudeLabel"
        android:layout_below="@id/gpsAltitudeSectionDivider"/>

    <TextView android:id="@+id/gpsAltitude"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignTop="@id/gpsAltitudeLabel"
        android:layout_alignBottom="@id/gpsAltitudeLabel"
        android:layout_toRightOf="@id/gpsAltitudeLabel"
        android:text="@string/notAvailable" />

    <TextView android:id="@+id/gpsRelativeAltitudeLabel"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/relativeAltitudeLabel"
        android:layout_below="@id/gpsAltitude"/>

    <TextView android:id="@+id/gpsRelativeAltitude"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignTop="@id/gpsRelativeAltitudeLabel"
        android:layout_alignBottom="@id/gpsRelativeAltitudeLabel"
        android:layout_toRightOf="@id/gpsRelativeAltitudeLabel"
        android:text="@string/not_available" />
```

### 清单9-1（续）

```
<!-- Standard Pressure Barometer Altitude -->
<TextView android:id="@+id/barometerAltitudeSectionHeading"
    style="@style/apptext"
    android:text="@string/barometerAltitudeLabel"
    android:layout_below="@id/gpsRelativeAltitudeLabel"
    android:layout_marginTop="10dip" />

<TextView android:id="@+id/barometerAltitudeSectionDivider"
    style="@style/line_separator"
    android:layout_below="@id/barometerAltitudeSectionHeading" />

<TextView android:id="@+id/barometerAltitudeLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/altitudeLabel"
    android:layout_below="@id/barometerAltitudeSectionDivider" />

<TextView android:id="@+id/barometerAltitude"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignTop="@id/barometerAltitudeLabel"
    android:layout_alignBottom="@id/barometerAltitudeLabel"
    android:layout_toRightOf="@id/barometerAltitudeLabel" />

<TextView android:id="@+id/barometerRelativeAltitudeLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/relativeAltitudeLabel"
    android:layout_below="@id/barometerAltitude" />

<TextView android:id="@+id/barometerRelativeAltitude"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignTop="@id/barometerRelativeAltitudeLabel"
    android:layout_alignBottom="@id/barometerRelativeAltitudeLabel"
    android:layout_toRightOf="@id/barometerRelativeAltitudeLabel" />

<TextView android:id="@+id/standardPressureLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/standardPressureLabel"
    android:layout_below="@id/barometerRelativeAltitude" />

<TextView android:id="@+id/standardPressure"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignTop="@id/standardPressureLabel"
    android:layout_alignBottom="@id/standardPressureLabel"
    android:layout_toRightOf="@id/standardPressureLabel"
    android:text="@string/notAvailable" />
```

```
<!-- MSLP Barometer Altitude -->
<TextView android:id="@+id/mslpBarometerAltitudeSectionHeading"
    style="@style/apptext"
    android:text="@string/mslpBarometerAltitudeLabel"
    android:layout_below="@id/standardPressureLabel"
    android:layout_marginTop="10dip" />
```

```
<TextView android:id="@+id/mslpBarometerAltitudeSectionDivider"
    style="@style/line_separator"
    android:layout_below="@id/mslpBarometerAltitudeSectionHeading" />
```

```
<TextView android:id="@+id/mslpBarometerAltitudeLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/altitudeLabel"
    android:layout_below="@id/mslpBarometerAltitudeSectionDivider"/>
```

```
<TextView android:id="@+id/mslpBarometerAltitude"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignTop="@id/mslpBarometerAltitudeLabel"
    android:layout_marginLeft="10dip"
    android:layout_toRightOf="@id/mslpBarometerAltitudeLabel"
    android:text="@string/notAvailable" />
```

```
<TextView android:id="@+id/mslpRelativeAltitudeLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/relativeAltitudeLabel"
    android:layout_below="@id/mslpBarometerAltitude"/>
```

```
<TextView android:id="@+id/mslpBarometerRelativeAltitude"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignTop="@id/mslpRelativeAltitudeLabel"
    android:layout_marginLeft="10dip"
    android:layout_toRightOf="@id/mslpRelativeAltitudeLabel"
    android:text="@string/notAvailable" />
```

```
<TextView android:id="@+id/mslpLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/mslpLabel"
    android:layout_below="@id/mslpBarometerRelativeAltitude"/>
```

```
<TextView android:id="@+id/mlp"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignTop="@id/mslpLabel"
    android:layout_alignBottom="@id/mslpLabel"
    android:layout_toRightOf="@id/mslpLabel"
    android:text="@string/notAvailable" />
```

### 清单9-1（续）

```
<ToggleButton
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_below="@id/mslpLabel"
    android:onClick="onToggleClick"
    android:textOff="Start Altitude"
    android:textOn="Compute Relative Altitude" />
</RelativeLayout>
```

代码片段 determine_altitude.xml

清单9-2显示了贯穿DetermineAltitudeActivity使用的成员数据和常量。这些内容在本章其余代码清单中进行介绍和引用。

### 清单9-2：DetermineAltitudeActivity成员数据和常量

```
private static final String TAG = "DetermineAltitudeActivity";
private static final int TIMEOUT = 1000; // 1 second
private static final long NS_TO_MS_CONVERSION = (long)1E6;

// System services
private SensorManager sensorManager;
private LocationManager locationManager;

// UI Views
private TextView gpsAltitudeView;
private TextView gpsRelativeAltitude;
private TextView barometerAltitudeView;
private TextView barometerRelativeAltitude;
private TextView mslpBarometerRelativeAltitude;
private TextView mslpView;

// Member state
private float gpsAlt;
private long lastGpsAltitudeTimestamp = -1;
private long lastBarometerAltitudeTimestamp = -1;
private float bestLocationAccuracy = -1;
private float lastBarometerAltitudeValue;
private float lastBarometerValue;
private double lastGpsAltitude;
private double currentGpsAltitude;
private boolean webServiceFetching;
private long lastErrorMessageTimestamp = -1;
```

清单9-3显示了DetermineAltitudeActivity的onCreate()方法。到目前为止，onCreate()中的大部分代码应该都很熟悉，因为它遵循已使用过的相同模式。
