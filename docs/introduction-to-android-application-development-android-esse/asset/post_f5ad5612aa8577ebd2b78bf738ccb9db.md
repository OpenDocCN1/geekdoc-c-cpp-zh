
```xml
android:icon="@android:drawable/ic_menu_add"
android:orderInCategory="2"
android:showAsAction="ifRoom|withText"
android:title="@string/action_add"/>
```

```xml
<item
android:id="@+id/menu_close"
android:icon="@android:drawable/ic_menu_close_clear_cancel"
android:orderInCategory="4"
android:showAsAction="ifRoom|withText"
android:title="@string/action_close"/>
```

```xml
<item
android:id="@+id/menu_help"
android:icon="@android:drawable/ic_menu_help"
android:orderInCategory="5"
android:showAsAction="never"
android:title="@string/action_help"/>
```

```xml
</menu>
```

Then, in your Activity, you need to inflate the menu using the onCreateOptionsMenu() method as follows:

```java
@Override
public boolean onCreateOptionsMenu(Menu menu) {
    getMenuInflater().inflate(R.menu.simple_action_bar, menu);
    return true;
}
```

This will add the action items to the ActionBar. Notice the item icon attributes in our menu layout. Android provides default icons for many common action types such as add, close, clear, cancel, or help. Using these default icons will save you a great amount of time, in addition to providing a consistent user experience across all applications that use those icons. Using your own icons may seem desirable, but doing so may confuse users who are not used to seeing the icon you provide for a common action.

## Action Overflow

Action items that you are not able to fit on the main ActionBar will be placed within the overflow section. Make sure to order your action items in the order of their importance and frequency of use. The third ActionBar from the top of Figure 10.13 also shows an action overflow menu item named help. This action item is accessible only after the overflow icon in the upper-right corner of the screen is touched.

If your application supports both small screens and large tablets, you may want your ActionBar to display differently based on the type of device. Since large tablets have more room on the ActionBar, you are able to fit more actions. With smaller screens, rather than having all of the actions displayed in the overflow, you should add a Toolbar to the bottom of your View and add the additional action items there. Before Android 5.0, support for a split ActionBar was available, but if your application makes use of the Theme.Material default theme of Android 5.0 and above, this is no longer supported and inserting a Toolbar at the bottom of your View is the preferred way for achieving the same result.

In certain scenarios, you may want to hide the ActionBar. This can be useful if your application requires going into full-screen mode, or if you have designed a game and don’t always want the ActionBar to be present. In order to hide the ActionBar, just add the following to your Activity:

```java
getActionBar().hide();
```

If you need to show the ActionBar again at a later point, you can do so with the following:

```java
getActionBar().show();
```

In Figure 10.14, the left and center screenshots display the ActionBar; in the right screenshot, the ActionBar is hidden.

In order to make your action item respond to touch events, you need to override the onOptionsItemSelected() method in your Activity. Here is how we defined the method in the SimpleActionMenu sample application:

```java
@Override
public boolean onOptionsItemSelected(MenuItem item) {
    switch (item.getItemId()) {
        case R.id.menu_add:
            Toast.makeText(this, "Add Clicked", Toast.LENGTH_SHORT).show();
            return true;
        case R.id.menu_close:
            finish();
            return true;
        case R.id.menu_help:
            Toast.makeText(this, "Help Clicked", Toast.LENGTH_SHORT).show();
            return true;
        default:
            return super.onOptionsItemSelected(item);
    }
}
```

![](img/931f28a06e14c31e8292242490ebd567_290_0.png)

Figure 10.14 Three screenshots of the SimpleActionMenu sample application show (left and center) a visible ActionBar with two action buttons, (center) the overflow item on top of the ActionBar and action buttons, and (right) no visible ActionBar after the Hide Action Bar button is pressed.

The onOptionsItemSelected() allows us to detect which item in the menu was interacted with, and we use a simple switch() statement to determine which item was selected using the IDs we defined within the menu layout file. Our example is very simple. For the Add and Help action items, we simply make a Toast display to the screen, and the Close action item actually ends the Activity by calling the finish() method.

## ActionBar Compatibility

To add an ActionBar to legacy applications running on devices with Android versions all the way back to 2.1 (API Level 7), you can use the Android support library in your project. Rather than using the regular Activity or FragmentActivity classes, you must use the AppCompatActivity class, which extends the FragmentActivity class of the v4 Support Library. The ActionBarActivity class found in older support libraries was used for adding the ActionBar to older versions of Android, but this class has since been deprecated for the new AppCompatActivity. In addition, you must set the theme of your application or Activity to Theme.AppCompat.

## Toolbar as ActionBar

To add a Toolbar to your application, you need to have added the appcompat-v7 support library as a dependency in your build.gradle app module file and then add the toolbar to your layout as shown here:

```xml
<android.support.v7.widget.Toolbar
android:id="@+id/toolbar"
android:layout_width="match_parent"
android:layout_height="@attr/actionBarSize"
android:background="@attr/colorPrimary" />
```

A Toolbar can be placed anywhere within the View hierarchy of your layout using the preceding code. If you want the Toolbar to be used as the ActionBar, there is an additional step you need to take in the onCreate() method of your AppCompatActivity. Add the following to set the Toolbar as your ActionBar:

```java
Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
setSupportActionBar(toolbar);
```

Finally, in order to access the support version of the ActionBar in your code, you must call the getSupportActionBar() method.

## Contextual Action Mode

Contextual action mode is useful for displaying actions you would like to make available to users when they have selected something from within an Activity.

## Floating Action Button

The FloatingActionButton is a recent addition to the Android design support library. The FloatingActionButton is used to perform a primary action of a particular Activity. For example, a contacts application would use a FloatingActionButton as the primary action for initiating the addition of a new contact by launching an “add contact” Activity.

> Tip
> Many of the code examples provided in this section are taken from the SimpleFloatingActionButton application. The source code for this application is provided for download on the book’s website.

Once you’ve added the design support library as a dependency or in your build.gradle file, you can add a floatingActionButton to your layout:

```xml
<android.support.design.widget.FloatingActionButton
android:id="@id/fab"
android:layout_width="wrap_content"
android:layout_height="wrap_content"
android:layout_anchorGravity="bottom|end"
android:layout_alignParentBottom="true"
android:layout_alignParentRight="true"
android:layout_marginBottom="25dp"
android:layout_marginEnd="25dp"
android:layout_marginRight="25dp"
android:clickable="true"
android:contentDescription="@string/fab"
android:elevation="6dp"
android:src="@android:drawable/ic_input_add"
android:tint="@android:color/white" />
```

Figure 10.15 shows a representation of the FloatingActionButton and Figure 10.16 shows where the FloatingActionButton has been placed.

## Actions Originating from Your Application's Content

You may need to make certain actions available from within your application's content area. If so, there are various UI elements that you can use for enabling actions. These UI elements include:

- Buttons
- Check boxes
- Radio buttons
- Toggle buttons and switches
- Spinners
- Text fields
- Seek bars
- Pickers

For a detailed look at these various user interface controls, see Chapter 7, “Exploring Building Blocks.”

![](img/931f28a06e14c31e8292242490ebd567_292_0.png)

Figure 10.15 A FloatingActionButton.
