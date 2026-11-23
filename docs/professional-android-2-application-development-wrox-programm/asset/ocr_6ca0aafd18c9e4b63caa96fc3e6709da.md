# CREATING A STANDARD PREFERENCE ACTIVITY FOR THE EARTHQUAKE VIEWER

Previously in this chapter you created a custom Activity to let users modify the application settings for the earthquake viewer. In this example you'll replace this custom Activity with the standard application settings framework described in the previous section.

+   1. Start by creating a new XML resource folder at res/xml. Within it create a new userpreferences.xml file. This file will define the settings UI for your earthquake application settings. Use the same controls and data sources as in the previous Activity, but this time create them using the standard application settings framework.

Be sure to use the preference keys you defined earlier.

```
<?xml version="1.0" encoding="utf-8"?>
<PreferenceScreen
    xmlns:android="http://schemas.android.com/apk/res/android">
    <CheckBoxPreference
        android:key="PREF_AUTO_UPDATE"
        android:title="Auto refresh"
        android:summary="Select to turn on automatic updating"
        android:defaultValue="true" />
    <ListPreference
        android:key="PREF_UPDATE_FREQ"
        android:title="Refresh frequency"
        android:summary="Frequency at which to refresh earthquake list"
        android:entries="@Array/array_freq_options"
        android:entryValues="@Array/update_freq_values"
        android:dialogTitle="Refresh frequency"
        android:defaultValue="60" />
    <ListPreference
        android:key="PREF_MIN_MAG"
        android:title="Minimum magnitude"
        android:summary="Select the minimum magnitude earthquake to report"
        android:entries="@Array/magnitude_options"
        android:entryValues="@Array/magnitude"
        android:dialogTitle="Magnitude"
        android:defaultValue="3" />
</PreferenceScreen>
```

+   2. Open the Preference Activity and modify its inheritance to extend PreferenceActivity:
+   public class UserPreferences extends PreferenceActivity

+   3. The Preference Activity will handle the controls used in the UI, so you can remove the variables used to store the checkbox and spinner objects. You can also remove the populateSpinners(), updateUIFromPreferences(), and savePreferences() methods.

+   4. Now update onCreate(). Remove all the references to the UI controls and the OK and Cancel buttons. Instead of using these, inflate the preferences UI file you created in Step 1: