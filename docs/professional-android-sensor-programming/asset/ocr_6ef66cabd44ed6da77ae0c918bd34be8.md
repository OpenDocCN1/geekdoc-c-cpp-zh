be suitable for more complex apps where problems such as Gimbal lock may occur. Because of these limitations, a quaternion representation of the current rotation may be preferable. For such cases, the SensorManager.getQuaternionFromVector() can be used to generate the quaternion representation.

# Implementation Details

Now it's time to jump into more of the implementation details of the app. The implementation for this part of the example app is located entirely in DetermineOrientationActivity.

The layout used for the DetermineOrientationActivity presents the user with a set of radio buttons as well as displays the data returned from the selected sensor in the screen. Listing 7-1 shows the layout for the activity.

```
**LISTING 7-1: Layout for DetermineOrientationActivity**

<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical" >

<RadioGroup android:id="@+id/sensorSelector"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_weight="wrap_content"
    android:layout_alignParentTop="true" >

<RadioButton android:id="@+id/gravitySensor"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="@string/gravitySensorLabel"
    android:checked="true"
    android:onClick="onSensorSelectorClick" />

<RadioButton android:id="@+id/accelerometerMagnetometer"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="@string/accelerometerMagnetometerLabel"
    android:checked="false"
    android:onClick="onSensorSelectorClick" />

<RadioButton android:id="@+id/gravityMagnetometer"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="@string/gravityMagnetometerLabel"
    android:checked="false"
    android:onClick="onSensorSelectorClick" />

<RadioButton android:id="@+id/rotationVector"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="@string/rotationVectorLabel"
    android:checked="false"
```