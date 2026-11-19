```
(Continued)
android:name="*.BatteryActivity*"
android:label="@string/title_activity_battery*"
android:parentActivityName=".SimpleHardwareActivity" >
    <meta-data
        android:name="android.support.PARENT_ACTIVITY*"
        android:value="com.introtoandroid.simplehardware.
SimpleHardwareActivity" />
</activity>
</application>
</manifest>
```

# Note

Within the previous manifest code listing, you may be wondering why there is a dot (.) in front of the <activity> tag name attributes. The dot is used as shorthand to specify that the SimpleHardware, SensorsActivity, and BatteryActivity classes belong to the package name specified in the manifest. We could have specified the entire package name path, but we have used the shorthand to save on typing the extra characters.

Here is a summary of what this file tells us about the SimpleHardware application:

+   - The application uses the package name com.introtoandroid.simplehardware.
+   - The application name and label are stored in the resource string called @string/app_name within the res/values/strings.xml resource file.
+   - The application theme is stored in the resource string called @style/AppTheme within the res/values/styles.xml/styles.xml files (there are two default files created for supporting devices’ themes).
+   - The application supports backup and restore with allowBackup set to true.
+   - The application icon is the PNG file called ic_launcher.png stored within the res/mipmap/ic_launcher.png directory (there are actually multiple versions for different pixel densities).
+   - The application has four activities (MenuActivity, SimpleHardwareActivity, SensorsActivity, and BatteryActivity).
+   - SimpleHardwareActivity is the primary entry point for the application because it handles the action android.intent.action.MAIN. This Activity shows in the application launcher because its category is android.intent.category.LAUNCHER. Each <activity> tag also defines a name and a label attribute.
+   - SensorsActivity and BatteryActivity both have a parentActivityName of SimpleHardwareActivity, defined once with the android:parentActivityName attribute of the <activity> tag to support the Up navigation feature on API 17+, and once in the <meta-data> tag to support this same feature on API versions 4 to 16.