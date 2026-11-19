```
<color name="theme_green_primary" ...>
<color name="theme_green_primary_dark" ...>
<color name="theme_green_primary_light" ...>
<color name="theme_green_accent" ...>
<color name="theme_green_background" ...>
<color name="theme_green_divider" ...>
<color name="theme_green_text_primary" ...>
<color name="theme_green_text_secondary" ...>
<color name="theme_green_text_primary_inverse" ...>
<color name="theme_green_text_secondary_inverse" ...>
<color name="theme_green_icon" ...>
<color name="theme_green_icon_inverse" ...>
<color name="theme_green_ripple" ...>
<color name="theme_green_window_background" ...>
```

Figure 11.2 Android Studio showing the colors of color resources in the far-right column.

```
<style name="Base" parent="Theme.AppCompat.Light">
    <item name="colorPrimary">@color/theme_green_primary</item>
    ...
</style>
```

Figure 11.3 Android Studio showing the colors of style attributes in the far-right column.

There are a few theme attributes you should be aware of for color branding your application. These attributes are useful when you have chosen a color palette for styling system attributes beyond the style color attributes:

+   - colorPrimary: Colors the ActionBar.
+   - colorAccent: Colors the accent color of View controls.
+   - colorPrimaryDark: Colors the status bar.
+   - colorControlHighlight: Colors the highlight that occurs when a View is touched.
+   - statusBarColor: Colors the status bar, but this attribute is only available for API Level 21+.
+   - navigationBarColor: Colors the navigation bar; may not be definable on devices with a hardware navigation bar and is only available on devices with API Level 21+.
+   - android:windowBackground: Colors the root background area of the application.

# Layout

Rather than discussing every detail of how the layouts seen in Figure 11.1 have been created, we ask that you refer to the StylesAndThemes application layout files. The activity_styles_and_themes.xml and the toolbar.xml file show the default layout