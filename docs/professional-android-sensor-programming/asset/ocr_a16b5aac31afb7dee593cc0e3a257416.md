If you're using a 3.1+ Android phone or tablet, then the `<uses-library>` isn't necessary — instead, just set the minimum SDK to at least 12. In that case, the app will be using the platform APIs instead of the add-on library:

```
<uses-sdk android:minSdkVersion="12" />
<uses-feature android:name="android.hardware.usb.accessory" />
```

In addition, for all Android OS versions, add an intent filter to launch the app immediately when it’s been connected via USB to a matching device listed in the accessory filter xml:

```
<intent-filter>
<action android:name="android.hardware.usb.action.USB_ACCESSORY_ATTACHED" />
< /intent-filter>
<meta-data
android:name="android.hardware.usb.action.USB_ACCESSORY_ATTACHED"
android:resource="@xml/accessory_filter" />
```

Listing 10-4 shows the AndroidManifest.xml file in its entirety for a 3.1+ AOA compatible device with the variations for 2.3.4+ devices commented out for your reference.

# LISTING 10-4: AndroidManifest.xml

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
package="com.example.temperaturesensor"
android:versionCode="1"
android:versionName="1.0" >
<-- Android 2.3.4+ devices: -->
<-- <uses-sdk android:minSdkVersion="10" /> -->
<-- Android 3.1+ devices -->
<uses-sdk android:minSdkVersion="12" />
<-- Android 3.1+ devices: -->
<uses-feature android:name="android.hardware.usb.accessory" />
<application android:icon="@drawable/icon" android:label="@string/app_name">
<-- Android 2.3.4+ devices: -->
<-- <uses-library android:name="com.android.future.usb.accessory" /> -->
<activity android:name="BaseActivity"
android:label="@string/app_name">
<intent-filter>
<action android:name="android.intent.action.MAIN" />
<category android:name="android.intent.category.LAUNCHER" />
</intent-filter>
<intent-filter>
<action android:name="android.hardware.usb.action.USB_ACCESSORY_ATTACHED" />
</intent-filter>
<meta-data
android:name="android.hardware.usb.action.USB_ACCESSORY_ATTACHED"
(UsbAccessory) intent.getParcelableExtra(UsbManager.EXTRA_ACCESSORY);
```