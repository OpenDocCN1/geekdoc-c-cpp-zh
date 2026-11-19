```
```xml
<uses-permission android:name="android.permission.BATTERY_STATS" />

<uses-feature android:name="android.hardware.sensor.accelerometer" />
<uses-feature android:name="android.hardware.sensor.barometer" />
<uses-feature android:name="android.hardware.sensor.compass" />
<uses-feature android:name="android.hardware.sensor.gyroscope" />
<uses-feature android:name="android.hardware.sensor.light" />
<uses-feature android:name="android.hardware.sensor.proximity" />
<uses-feature android:name="android.hardware.sensor.stepcounter" />
<uses-feature android:name="android.hardware.sensor.stepdetector" />

<application
    android:allowBackup="true"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:theme="@style/AppTheme" >
    <activity
        android:name=".SimpleHardwareActivity"
        android:label="@string/app_name" >
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
    <activity
        android:name=".SensorsActivity"
        android:label="@string/ticle_activity_sensors"
        android:parentActivityName=".SimpleHardwareActivity" >
        <meta-data
            android:name="android.support.PARENT_ACTIVITY"
            android:value="com.introtoandroid.simplehardware.
SimpleHardwareActivity" />
    </activity>
    <activity
    <activity
```
```