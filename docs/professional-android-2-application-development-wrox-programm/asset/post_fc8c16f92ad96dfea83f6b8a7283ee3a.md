
To create a widget for your application you need to create three components:

- A layout resource that defines the UI for the widget
- An XML definition file that describes the metadata associated with the widget
- An Intent Receiver that defines and controls the widget

You can create as many widgets as you want for a single application, or have an application that consists of a single widget. Each widget can use the same size, layout, refresh rate, and update logic, or they can all use different ones. In many cases it can be useful to offer multiple versions of your widgets in different sizes.

## Creating the Widget Layout

The first step in creating your widget is to design and implement its user interface.

Construct your widget's UI as you would other visual components in Android, as described in Chapter 4. Best practice is to define your widget layout using XML as an external layout resource, but it's also possible to lay out your UI programmatically within the Intent Receiver's onCreate method.

## Widget Design Guidelines

Widgets are often displayed alongside both native and third-party widgets, so it's important that yours conform to design standards. This is particularly important because widgets are most often used on the home screen.

There are widget UI design guidelines for controlling both layout size and visual styling. The former is rigidly enforced while the latter is a guide only; both are summarized in the following sections. Additional detail can also be found on the Android Developers Widget Design Guidelines site at http://developer.android.com/guide/practices/ui_guidelines/widget_design.html

## Widget Layout Sizes

The default Android home screen is divided into a four-by-four grid of cells, each a minimum of 74×74 device-independent pixels (dp). To select the height and width of your widget, start by calculating the number of cells you wish to use. The total pixels required will be 74 times the cell count minus two pixels for padding, as shown in the following formula:

```
Minimum size in dp = (Cell count * 74dp) - 2dp
```

Where your minimum dimensions don't match the exact dimensions of the home screen cells, your widget's size will be rounded up to fill all the cells.

Widget dimensions are specified in the widget settings file, as described later in this chapter.

## Widget Visual Styling

The visual styling of your widget, your application's presence on the home screen, is very important. You should ensure that its style is consistent with that of your application, as well as with those of the other home-screen components.

It's beyond the scope of this book to describe the widget style promoted by Google in detail, but note the description available at the Widget UI guidelines link given earlier. Google's description includes the image resources used to create the native Android widgets shipped with Google Experience devices.

App Widgets fully support transparent backgrounds and allow the use of NinePatches and partially transparent PNG-drawable resources.

## Supported Widget Views and Layouts

Because of security and performance considerations there are several restrictions on the layouts and Views available to you when you're constructing your widget UI.

In general, the following Views are unavailable for App Widget layouts and will result in a null pointer error (NPE) if used:

- All custom Views
- Descendants of the allowed Views
- EditText

Currently, the layouts available are limited to:

- FrameLayout
- LinearLayout
- RelativeLayout

The Views they contain are restricted to:

- AnalogClock
- Button
- Chronometer
- ImageButton
- ImageView
- ProgressBar
- TextView

The Text Views and Image Views are particularly useful. Later in this chapter you'll see how to use the Image View in conjunction with the SelectionStateDrawable resource to create interactive widgets with little or no code.

Listing 10-1 shows a sample layout resource used to define the UI of an App Widget.

### LISTING 10-1: App Widget XML layout resource

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="horizontal"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:padding="10sp">
<ImageView
    android:id="@+id/widget_image"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:src="@drawable/icon" />
<TextView
    android:id="@+id/widget_text"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:text="Text Goes Here" />
</LinearLayout>
```

## Defining Your Widget Settings

Widget definition resources are stored as XML in the res/xml folder of your project. The appwidget-provider tag lets you describe the widget metadata that defines the size, layout, and update rate for your widget using the following attributes:

- initialLayout The layout resource to use in constructing the widget's user interface.
- minWidth / minHeight Respectively, the minimum width and minimum height of the widget, as described in the previous section.
- label The title used by your widget in the widget-picker.
- updatePeriodMillis The minimum period between widget updates in milliseconds. Android will wake the device to update your widget at this rate, so you should specify at least an hour. Ideally your widget shouldn't use this update technique more than once or twice daily. More details on this and other update techniques are provided later in this chapter.
- configure You can optionally specify a fully qualified Activity to be launched when your widget is added to the home screen. This Activity can be used to specify widget settings and user preferences. Using a configuration Activity is described later in this chapter.

Listing 10-2 shows the widget resource file for a two-cell-by-two-cell widget that updates once every hour and uses the layout resource defined in the previous section.

```
LISTING 10-2: App Widget Provider definition

<?xml version="1.0" encoding="utf-8"?>
<appwidget-provider
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:initialLayout="@layout/my_widget_layout"
    android:minWidth="146dp"
    android:minHeight="146dp"
    android:label="My App Widget"
    android:updatePeriodMillis="3600000"
/>
```

## Creating Your Widget Intent Receiver and Adding It to the Application Manifest

Widgets are implemented as Intent Receivers with Intent Filters that catch broadcast Intents, which request widget updates using the AppWidget.ACTION_APPWIDGET_UPDATE, DELETED, ENABLED, and DISABLED actions. You can create your widget by extending the IntentReceiver class directly and interpreting those broadcast Intents by overriding the onReceive method.

The AppWidgetProvider class provides a simplified alternative by encapsulating the Intent processing and presenting you with event handlers for the update, delete, enable, and disable events.

Listing 10-3 shows a simple widget implementation that extends AppWidgetProvider and overrides the onUpdate method:

```
import android.appwidget.AppWidgetManager;
import android.appwidget.AppWidgetProvider;
import android.content.Context;

public class MyAppWidget extends AppWidgetProvider {
    @Override
    public void onUpdate(Context context,
                         AppWidgetManager appWidgetManager,
                         int[] appWidgetIds) {
        // TODO Update the Widget UI.
    }
}
```

Widgets are added to the application manifest much like other Intent Receivers. However, to specify an Intent Receiver as an App Widget you need to add two additional tags to its manifest node (Listing 10-4).

- An Intent Filter for the android.appwidget.action.APPWIDGET_UPDATE action
- A reference to the metadata XML resource that describes your widget

```
<receiver android:name=".MyAppWidget" android:label="My App Widget">
    <intent-filter>
        <action android:name="android.appwidget.action.APPWIDGET_UPDATE" />
    </intent-filter>
    <meta-data
        android:name="android.appwidget.provider"
        android:resource="@xml/my_app_widget_info" />
</receiver>
```
