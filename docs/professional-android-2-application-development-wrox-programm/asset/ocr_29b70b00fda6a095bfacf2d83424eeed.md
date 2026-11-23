+   > Preference Activity An extension of PreferenceActivity that will be used to host your application preference screens.

+   > Shared Preference Change Listener An implementation of the onSharedPreferenceChangeListener class used to listen for changes to Shared Preferences.

The Activity Preference framework is a powerful tool for creating fully customizable dynamic preference screens. The full range of possibilities available through this framework is beyond the scope of this book; however, the following sections will introduce it and demonstrate how to create and use each of the components described above.

# Defining a Preference Screen Layout in XML

The most important part of the Preference Activity is the XML layout. Unlike in the standard UI layout, preference definitions are stored in the res/xml resources folder.

While conceptually they are similar to the UI layout resources described in Chapter 4, Preference Screen layouts use a specialized set of controls designed specifically to create preference screens like those used for system settings. These native preference controls are described in the next section.

Each preference layout is defined as a hierarchy, beginning with a single PreferenceScreen element:

```
<?xml version="1.0" encoding="utf-8"?>
<PreferenceScreen
 xmlns:android="http://schemas.android.com/apk/res/android">
 </PreferenceScreen>
```

You can include additional Preference Screen elements, each of which will be represented as a selectable element that will display a new screen if clicked.

Within each Preference Screen you can include any combination of PreferenceCategory and PreferenceControl elements. Preference Category elements, shown in the following snippet, are used to break each Preference Screen into subcategories using a title bar separator:

```
<PreferenceCategory
 android:title="My Preference Category"/>
</PreferenceCategory>
```

Figure 6-2 shows the SIM card lock, passwords, and credential storage Preference Categories used in the "Location & security" Preference Screen.

![](bbox=[0.57, 0.54, 0.88, 0.91])

All that remains is to add the preference controls that will be used to set the application preferences. While the specific attributes available for each preference control vary, each of them includes at least the following four:

+   > android:key The Shared Preference key the selected value will be recorded against.