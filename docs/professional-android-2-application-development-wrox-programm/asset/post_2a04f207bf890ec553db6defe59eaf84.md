
```java
Cursor c = getContentResolver().query(searchQuery, null, null, null, null);
startManagingCursor(c);

String[] from = new String[] {SearchManager.SUGGEST_COLUMN_TEXT_1};
int[] to = new int[] {android.R.id.text1};
SimpleCursorAdapter searchResults = new SimpleCursorAdapter(this,
android.R.layout.simple_list_item_1, c, from, to);
setListAdapter(searchResults);
}
}
```

- 9. Open the application Manifest and add the new EarthquakeSearch Activity. Make sure you add an Intent Filter for the SEARCH action in the DEFAULT category. You will also need to add a <meta-data> tag that specifies the searchable XML resource you created in Step 2.

```xml
<activity android:name=".EarthquakeSearch"
android:label="Earthquake Search">
<intent-filter>
<action android:name="android.intent.action.SEARCH" />
<category android:name="android.intent.category.DEFAULT" />
</intent-filter>
<meta-data
android:name="android.app.searchable"
android:resource="@xml/searchable" />
</activity>
```

- 10. The final step is to add a new <meta-data> tag to the <application> node in the manifest that describes the EarthquakeSearch Activity as the default search provider for the application.

```xml
<application android:icon="@drawable/icon">
<meta-data
android:name="android.default_searchable"
android:value=".EarthquakeSearch"
/>
[ ... existing application node ... ]
</application>
```

All code snippets in this example are part of the Chapter 10 Earthquake project, available for download at Wrox.com.

If you run this application, pressing the hardware search key in any of the Activities will provide a search box that returns suggestions and search results as you type. To have your results available in the home screen Quick Search Box, you will need to go to Settings > Search > Searchable Items and tick the “Earthquake” item.

## CREATING LIVE WALLPAPER

Live Wallpaper is a new way to add an application component to the home screen introduced in Android 2.1 (API level 7). Live Wallpaper lets you create dynamic, interactive home-screen backgrounds, providing you with an exciting new alternative for displaying information to your users directly on the home screen.

Live Wallpaper uses a Surface to render a dynamic display and listens for screen touch events to let users interact with the display.

To create a new Live Wallpaper you need three components:

- A Live Wallpaper XML resource
- A Wallpaper Service implementation
- A Wallpaper Engine implementation (returned through the Wallpaper Service)

### Creating a Live Wallpaper Definition Resource

The Live Wallpaper resource definition is an XML file stored in the res/xml folder. Use attributes within the `<wallpaper>` tag to define the author name, wallpaper description, and thumbnail to display in the Live Wallpaper gallery at run time. You can also use the `settingsActivity` tag to specify an Activity to launch to configure the wallpaper’s settings.

### Listing 10-25: Sample Live Wallpaper resource definition

```xml
<wallpaper xmlns:android="http://schemas.android.com/apk/res/android"
    android:author="@string/author"
    android:description="@string/description"
    android:thumbnail="@drawable/wallpapericon"
/>
```

Note that you must use references to existing string resources for the author and description attribute values. String literals are not valid.

### Creating a Wallpaper Service

Extend the `WallpaperService` class to create a wrapper Service that instantiates a Wallpaper Service Engine class.

All the drawing and interaction for Live Wallpaper is handled in the Wallpaper Service Engine class described later in this chapter. Override the `onCreateEngine` handler to return a new instance of your custom Wallpaper Service Engine as shown in Listing 10-26.

### Listing 10-26: A Live Wallpaper Service

```java
public class MyWallpaperService extends WallpaperService {
    @Override
    public Engine onCreateEngine() {
        return new MyWallpaperServiceEngine();
    }
}
```

Once you’ve created it, add your Live Wallpaper Service to your application manifest using the `<service>` tag. A Live Wallpaper must also include an Intent Filter to listen for the android.service.wallpaper.WallpaperService action, and a <meta-data> node that specifies the android.service.wallpaper as the name attribute, and associates it with the resource file described in the previous section using a resource attribute.

Your Live Wallpaper Service must also require the android.permission.BIND_WALLPAPER permission using the android:permission attribute. Listing 10-27 shows how to add the Live Wallpaper from Listing 10-26 to the manifest.

### Listing 10-27: Adding a Live Wallpaper Service to the manifest

```xml
<service android:name=".MyWallpaperService"
    android:permission="android.permission.BIND_WALLPAPER">
    <intent-filter>
        <action android:name="android.service.wallpaper.WallpaperService" />
    </intent-filter>
    <meta-data
        android:name="android.service.wallpaper"
        android:resource="@xml/wallpaper" />
</service>
```

### Creating a Wallpaper Service Engine

The WallpaperService.Engine class is where you create the Live Wallpaper itself.

The Wallpaper Service Engine encapsulates a Surface which is used to display the wallpaper and handle touch events. A Surface is a specialized drawing canvas that supports updates from background threads, making it ideal for creating smooth, dynamic, and interactive graphics. Both the Surface View, and handling touch events, are covered in more detail in Chapter 15.

To implement your own Wallpaper Service engine, extend the WallpaperService.Engine class. Before you can start drawing on the Surface, you must wait for it to complete initialization, indicated by the onSurfaceCreated event handler.

The Wallpaper Service Engine also includes an onTouchEvent callback to provide user-interactivity with the wallpaper, and the onOffsetsChanged handler to notify you that the parent Activity (usually the home screen) has been offset (panned).

### Listing 10-28: Wallpaper Service Engine skeleton code

```java
public class MyWallpaperServiceEngine extends WallpaperService.Engine {
    @Override
    public void onCreate(SurfaceHolder surfaceHolder) {
        super.onCreate(surfaceHolder);
        // TODO Handle initialization.
    }
}

@Override
public void onOffsetsChanged(float xOffset, float yOffset,
                             float xOffsetStep, float yOffsetStep,
                             int xPixelOffset, int yPixelOffset) {
    super.onOffsetsChanged(xOffset, yOffset, xOffsetStep, yOffsetStep,
                           xPixelOffset, yPixelOffset);
    // TODO Handle homescreen offset events.
}

@Override
public void onTouchEvent(MotionEvent event) {
    super.onTouchEvent(event);
    // TODO Handle touch and motion events.
}

@Override
public void onSurfaceCreated(SurfaceHolder holder) {
    super.onSurfaceCreated(holder);
    // TODO Surface has been created, run the Thread that will
    // update the display.
}
```

## SUMMARY

In this chapter you learned how to create App Widgets and Live Folders for your application.

In particular you saw how to do the following:

- Implement widgets and add them to your applications.
- Control the update rate of your widgets by setting the minimum refresh rate or using Intents and Alarms.
- Update the UI of your widgets using Remote Views.
- Add interactivity to your widgets.
- Create and register a Live Folder for your application's Content Provider.
- Add a projection to your Content Provider to provide a Live Folder schema.
- Create and use Live Wallpaper.
- Add search to your application and surface search results to the Quick Search Box.

In the following chapter you will explore the audiovisual APIs available in Android. You'll take a look at multimedia playback and recording using the microphone and camera.
