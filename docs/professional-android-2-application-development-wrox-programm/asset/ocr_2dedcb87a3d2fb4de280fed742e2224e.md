was taken. All these properties are available via get methods on the Location object. In some instances additional details will be included in the extras Bundle.

# 'Where Am I?' Example

The following example —Where Am I?—features a new Activity that finds the device’s current location using the GPS Location Provider. You will expand on this example throughout the chapter as you learn new geographic functionality.

![](bbox=[0.09, 0.26, 0.82, 0.34])

+   1. Create a new Where Am I? project with a WhereAmI Activity. This example uses the GPS provider (either mock or real), so modify the manifest file to include the <uses-permission> tags for ACCESS_FINE_LOCATION and INTERNET.

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.paad.whereami">
    <application android:icon="@drawable/icon">
        <activity
            android:name=".WhereAmI"
            android:label="@string/app_name">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
    <uses-permission
        android:name="android.permission.ACCESS_FINE_LOCATION" />
</manifest>
```

+   2. Modify the main.xml layout resource to include an android:id attribute for the TextView control so that you can access it from within the Activity.

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent">
    <TextView
        android:id="@+id/myLocationText"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:text="@string/hello" />
</LinearLayout>
```