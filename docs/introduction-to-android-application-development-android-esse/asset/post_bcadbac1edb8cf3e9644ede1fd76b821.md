
(Continued)

```
android:layout_width="wrap_content"
android:layout_height="wrap_content"
android:layout_above="@id/bottom_bar"
android:layout_alignParentEnd="true"
android:layout_marginBottom="@dimen/mediumdp"
android:layout_marginEnd="@dimen/mediumdp"
android:contentDescription="@string/fab"
android:elevation="@dimen/highEle"
android:src="@android:drawable/ic_input_add"
android:tint="@color/default_fab_tint" />
```

The elevation attribute determines how much of a shadow will be applied to a particular view emphasizing the importance of that view through elevation. A 0dp elevation means there is no shadow at all and would be considered that of a background, whereas the recommended elevation for a FloatingActionButton is 6dp, alerting the user of the button’s importance. FloatingActionButtons are used for emphasizing a primary action of an activity such as adding or creating, and that emphasis occurs by applying elevation.

## Toolbar as Bottom Bar

On older versions of Android, you were able to split an ActionBar. This was useful if your application needed to include action items on the ActionBar where—on smaller screens—there may not be enough room for displaying all the actions you would like displayed. Rather than filling up the overflow menu with action items, you could choose to split the ActionBar so that it would appear at the bottom of the application for including the action items on the bottom bar. This same functionality can be achieved by including a Toolbar at the bottom of your application’s layout.

Here, we see the Toolbar to be used as the bottom bar of the activity_styles_and_themes.xml file defined, which will appear at the bottom of the layout. Inside the Toolbar there is a LinearLayout with three ImageButtons with default Android icons applied as the android:src attribute. Here’s the implementation for the Toolbar as the bottom bar:

```
<android.support.v7.widget.Toolbar
    android:id="@+id/bottom_bar"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_alignParentBottom="true"
    android:background="@color/default_toolbar"
    android:elevation="@dimen/midEle"
    android:minHeight="?attr/actionBarSize"
    android:theme="@style/Toolbar">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="@android:color/transparent"
        android:orientation="horizontal">

        <ImageButton
            android:id="@+id/map_button"
            android:layout_width="wrap_content"
            android:layout_height="match_parent"
            android:contentDescription="@string/map"
            android:src="@android:drawable/ic_dialog_map" />

        <ImageButton
            android:id="@+id/email_button"
            android:layout_width="wrap_content"
            android:layout_height="match_parent"
            android:contentDescription="@string/email"
            android:src="@android:drawable/ic_dialog_email" />

        <ImageButton
            android:id="@+id/info_button"
            android:layout_width="wrap_content"
            android:layout_height="match_parent"
            android:contentDescription="@string/info"
            android:src="@android:drawable/ic_dialog_info" />

    </LinearLayout>
</android.support.v7.widget.Toolbar>
```

You will notice the ImageButton's laid out horizontally across the Toolbar in Figure 11.1.

## Application Branding

To enhance your application's brand, you may want to consider styling a few attributes.
Below is the application theme of Brand.Green. Notice the android:windowBackground attribute defined for controlling the color of the background area of the app; the colorPrimaryDark attribute for controlling the color of the status bar; the colorPrimary attribute for controlling the color of the ActionBar/Toolbar; the colorAccent attribute for coloring the control accents; the colorControlHighlight attribute for controlling the highlight color; the android:textColor attribute for controlling the color of text in the application; and the android:textColorHint color for controlling the color of the TextInputLayout label from the hint attribute of the EditText:

```
<style name="Brand.Green" parent="Brand">
    <!-- android:windowBackground colors the root background area of the app -->
    <item name="android:windowBackground">@color/theme_green_window_background</item>
    <!-- colorPrimaryDark colors the status bar -->
    <item name="colorPrimaryDark">@color/theme_green_primary_dark</item>
    <!-- colorPrimary colors the action bar and toolbar -->
    <item name="colorPrimary">@color/theme_green_primary</item>
    <!-- colorAccent colors the floating action button and accents of controls -->
    <item name="colorAccent">@color/theme_green_accent</item>
    <!-- colorControlHighlight controls the material ripple color -->
    <item name="colorControlHighlight">@color/theme_green_control_highlight</item>
    <!-- android:textColor controls the color of text in the app -->
    <item name="android:textColor">@color/theme_green_text_color</item>
    <!-- android:textColorHint controls the color of hint in the EditText -->
    <item name="android:textColorHint">@color/theme_green_primary_dark</item>
</style>
```

Here is the Toolbar.Green theme. Notice the colorBackground attribute is defined for controlling the overflow menu color. The textColorPrimary attribute controls the Toolbar title color, the textColorSecondary attribute controls the overflow icon color, and that textColor attribute controls the Toolbar text color—in this case—the color of the text in the overflow menu:

```
<style name="Toolbar.Green" parent="Toolbar">
    <!-- toolbar overflow background color controlled with colorBackground -->
    <item name="android:colorBackground">@color/theme_green_accent</item>
    <!-- toolbar title color controlled with textColorPrimary -->
    <item name="android:textColorPrimary">@color/theme_green_text_color</item>
    <!-- toolbar overflow icon color controlled with textColorSecondary -->
    <item name="android:textColorSecondary">@color/theme_green_text_color</item>
    <!-- toolbar overflow text color controlled with textColor -->
    <item name="android:textColor">@color/theme_green_toolbar_overflow_text_color</item>
</style>
```

To apply the Brand.Green theme, simply add it to the android:theme attribute of the <application> tag for global application styling, or the <activity> tag for a given Activity to style just that Activity. The code here shows applying the Brand.Green theme to the GreenBrandActivity:

```
<activity
    android:name=".com.introtoandroid.stylesandthemes.GreenBrandActivity"
    android:label="@string/title_activity_green_brand"
    android:theme="@style/Brand.Green"/>
```

To apply the Toolbar.Green theme to a Toolbar, simply add it to the android:theme attribute of the Toolbar. The code here shows the application of the Toolbar.Green theme to the Toolbar widget of the green_toolbar.xml file:

```
android:background="@color/theme_green_primary"
android:theme="@style/Toolbar.Green"
```

Note that we have applied a background color to the Toolbar to help control the branding.

## Dividers and Gaps

Another technique for creating visually appealing applications is to use dividers and gaps within your content layout. Dividers are small, 1-dp wide lines that appear to create visual divisions between content. Gaps are larger, sometimes 8dp, and make use of what's known as a white space for creating divisions in layouts. The StylesAndThemes application makes use of both dividers and gaps. Here is a divider:

```
<View
    android:background="@color/layout_divider_color"
    android:layout_width="match_parent"
    android:layout_height="1dp"
    android:alpha="0.1"/>
```

And here is a gap:

```
<View
    android:background="@android:color/transparent"
    android:layout_width="match_parent"
    android:layout_height="8dp"/>
```

The gap uses a background value of `transparent` so that the android:windowBackground color shows through.

The StylesAndThemes application makes use of multiple dividers. Rather than applying these attributes directly to every single View that represents a divider, for example, a single divider style could be defined in the `styles.xml` file as shown here:

```
<style name="LayoutDivider">
    <item name="android:background">@color/layout_divider_color</item>
    <item name="android:layout_width">match_parent</item>
    <item name="android:layout_height">@dimen/divider</item>
    <item name="android:alpha">0.1</item>
</style>
```

Then, in your layout, you would only need to add a single line of code to achieve the same result. This is a great way to reuse code rather than repeating the same code everywhere. When you need to change how the style looks, you only have to make one change in the defined style, rather than having to update every single View in the layout. Here is the previously defined style applied to a View that acts as a divider:

```
<View style="@style/LayoutDivider" />
```

## Menu

Another way to provide branding to your application is to style any menus that your application displays. Menus overlay other UI elements, so it is important that, in addition to complementary colors, any colors you apply to a menu have the proper contrast to your application's theme.

## The Results Applied

Now that you've seen how to implement themes and styles for your application and its activities and views, it would be nice to see the result of those styles when applied. If you are not able to see this application in color, that's okay—effort has been made to make these themes and styles accessible with proper contrast when viewed in black and white. If you run the styles and themes application on your own device or emulator, you should be able to see the colors applied. If you're looking at the resulting image in this book in black and white, you'll see the difference in how the use of space has given this layout a much-needed facelift compared to that of the same layout seen in Figure 11.1. Figure 11.4 shows the results of those themes and styles applied to the GreenBrandActivity.

## Typography

Another way to make your application stand out is to make use of different fonts. Fonts can provide attitude to your application. Some fonts may be more appropriate for serious applications such as business or finance, where other fonts may be more appropriate
