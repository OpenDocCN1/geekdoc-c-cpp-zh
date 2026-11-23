+   - android:title The text displayed to represent the preference.
+   - android:summary The longer text description displayed in a smaller font below the title text.
+   - android:defaultValue The default value that will be displayed (and selected) if no preference value has been assigned to this preference key.

Listing 6-3 shows a sample Preference Screen that includes a Preference Category and CheckBox Preference.

```
LISTING 6-3: A simple Shared Preferences screen
<?xml version="1.0" encoding="utf-8"?>
<PreferenceScreen
    xmlns:android="http://schemas.android.com/apk/res/android">
    <PreferenceCategory
        android:title="My Preference Category"/>
    <CheckBoxPreference
        android:key="PREF_CHECK_BOX"
        android:title="Check Box Preference"
        android:summary="Check Box Preference Description"
        android:defaultValue="true" />
    </PreferenceCategory>
</PreferenceScreen>
```

This Preference Screen will appear as shown in Figure 6-3.

# Native Preference Controls

Android includes several preference controls to build your Preference Screens:

+   - CheckBoxPreference A standard preference checkbox control. Used to set preferences to true or false.
+   - EditTextPreference Allows users to enter a string value as a preference. Selecting the preference text will display a text entry dialog.
+   - ListPreference The preference equivalent of a spinner. Selecting this preference will display a dialog box containing a list of values from which to select. You can specify different arrays to contain the display text and selection values.
+   - RingtonePreference A specialized List Preference that presents the list of available ringtones for user selection. This is particularly useful when you're reconstructing a screen to configure notification settings.

![](bbox=[0.63, 0.53, 0.93, 0.91])

FIGURE 6-3