
```
android:id="@+id/pick_contact_button"
android:layout_width="fill_parent"
android:layout_height="wrap_content"
android:text="Pick Contact"
/>
</LinearLayout>
```

- 7. Override the onCreate method of the ContentPickerTester to add a click listener to the Button so that it implicitly starts a new sub-Activity by specifying the ACTION_PICK and the contact database URI (content://contacts/):

```
package com.paad.contactpicker;

import android.app.Activity;
import android.content.Intent;
import android.database.Cursor;
import android.net.Uri;
import android.os.Bundle;
import android.provider.Contacts.People;
import android.view.View;
import android.view.View.OnClickListener;
import android.widget.Button;
import android.widget.TextView;

public class ContentPickerTester extends Activity {
```

```
public static final int PICK_CONTACT = 1;

@Override
public void onCreate(Bundle icicle) {
    super.onCreate(icicle);
    setContentView(R.layout.contentpickertester);

    Button button = (Button)findViewById(R.id.pick_contact_button);

    button.setOnClickListener(new OnClickListener() {
        @Override
        public void onClick(View view) {
            Intent intent = new Intent(Intent.ACTION_PICK,
                    Uri.parse("content://contacts/"));
            startActivityForResult(intent, PICK_CONTACT);
        }
    });
}
}
```

- 8. When the sub-Activity returns, use the result to populate the TextView with the selected contact's name:

```
@Override
public void onActivityResult(int reqCode, int resCode, Intent data) {
    super.onActivityResult(reqCode, resCode, data);

    switch(reqCode) {
        case (PICK_CONTACT) : {
            if (resCode == Activity.RESULT_OK) {
                Uri contactData = data.getData();
                Cursor c = managedQuery(contactData, null, null, null);
                c.moveToFirst();
                String name = c.getString(c.getColumnIndexOrThrow(People.NAME));
                TextView tv = (TextView) findViewById(R.id.selected_contact_textview);
                tv.setText(name);
                break;
            }
        }
    }
}
```

- 9. With your test harness complete, simply add it to your application manifest. You’ll also need to add a READ_CONTACTS permission within a uses-permission tag, to allow the application to access the contacts database.

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.paad.contactpicker"
    android:versionCode="1"
    android:versionName="1.0">
    <application android:icon="@drawable/icon">
        <activity android:name="ContactPicker"
                  android:label="@string/app_name">
            <intent-filter>
                <action android:name="android.intent.action.PICK"/>
                <category android:name="android.intent.category.DEFAULT"/>
                <data android:path="contacts" android:scheme="content"/>
            </intent-filter>
        </activity>
        <activity android:name="ContactPickerTester"
                  android:label="Contact Picker Test">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <uses-permission android:name="android.permission.READ_CONTACTS"/>
    </application>
</manifest>
```

All code snippets in this example are part of the Chapter 5 Contact Picker project, available for download at Wrox.com.

When your Activity is running, press the button. The contact picker Activity should be shown as in Figure 5-1.

Once you select a contact, the parent Activity should return to the foreground with the selected contact name displayed, as shown in Figure 5-2.

## Using Intent Filters for Plug-Ins and Extensibility

You’ve now learned how to create implicit Intents to launch Activities, but that’s only half the story. Android also lets future packages provide new functionality for existing applications, using Intent Filters to populate menus dynamically at run time.

This provides a plug-in model for your Activities that lets them take advantage of future functionality, provided through application components you haven’t yet conceived of, without your having to modify or recompile your projects.

The addIntentOptions() method available from the Menu class lets you specify an Intent that describes the data acted upon by the Menu. Android resolves this Intent and returns every action specified in Intent Filters that match the specified data. A new Menu Item is created for each, with the text populated from the matching Intent Filters’ labels.

The elegance of this concept is best explained by example. If the data your Activity displays is a list of places, the Menu Items available might include View and ‘’ Show directions to.’’ Jump a few years ahead and you’ve created an application that interfaces with your car, allowing your phone to handle driving. Thanks to the runtime menu generation, when a new Intent Filter — with a DRIVE_CAR action — is included within the new Activity’s node, Android will automatically add this action as a new Menu Item in your earlier application.

Runtime menu population provides the ability to retrofit functionality when you create new components capable of performing actions on a given type of data. Many of Android’s native applications use this functionality, giving you the ability to provide additional actions to native Activities.

## Supplying Anonymous Actions to Applications

To use this mechanism to make your Activity’s actions available anonymously for existing applications, publish them using intent-filter tags within their manifest nodes.

The Intent Filter describes the action it performs and the data upon which it can be performed. The latter will be used during the Intent resolution process to determine when this action should be available. The category tag must be either ALTERNATIVE or SELECTED_ALTERNATIVE or both. The text used for the Menu Items is specified by the android:label attribute.

Listing 5-10 shows an example of an Intent Filter used to advertise an Activity’s ability to nuke moon-bases from orbit.

![](img/5eb9f29342b60beb1c2227e9ed685767_186_0.png)

FIGURE 5-1

![](img/5eb9f29342b60beb1c2227e9ed685767_186_1.png)

FIGURE 5-2

### LISTING 5-10: Advertising-supported Activity actions

```
<activity android:name=".NostromoController">
    <intent-filter android:label="Nuke From Orbit">
        <action android:name="com.pad.nostromo.NUKE_FROM_ORBIT" />
        <data android:mimeType="vnd.moonbase.cursor.item*/**"/>
        <category android:name="android.intent.category.ALTERNATIVE" />
        <category android:name="android.intent.category.SELECTED_ALTERNATIVE" />
    </intent-filter>
</activity>
```

The Content Provider and other code needed for this example to run aren’t provided; in the following sections you’ll see how to write the code that adds this action dynamically to another Activity’s Menu.

## Incorporating Anonymous Actions in Your Activity's Menu

To add Menu Items to your Menus dynamically at run time, use the addIntentOptions method on the Menu object in question: pass in an Intent that specifies the data for which you want to provide actions. Generally this will be handled within your Activities’ onCreateOptionsMenu or onCreateContextMenu handlers.

The Intent you create will be used to resolve components with Intent Filters that supply actions for the data you specify. The Intent is being used to find actions, so don’t assign it one; it should specify only the data to perform actions on. You should also specify the category of the action, either CATEGORY_ALTERNATIVE or CATEGORY_SELECTED_ALTERNATIVE.

The skeleton code for creating an Intent for menu-action resolution is shown here:

```
Intent intent = new Intent();
intent.setData(MyProvider.CONTENT_URI);
intent.addCategory(Intent.CATEGORY_ALTERNATIVE);
```

Pass this Intent to addIntentOptions on the Menu you wish to populate, as well as any option flags, the name of the calling class, the menu group to use, and the menu ID values. You can also specify an array of Intents you’d like to use to create additional menu items.

Listing 5-11 gives an idea of how to dynamically populate an Activity menu that would include the “moon-base nuker” action from Listing 5-10.

### LISTING 5-11: Dynamic Menu population from advertised actions

```
@Override
public boolean onCreateOptionsMenu(Menu menu) {
    super.onCreateOptionsMenu(menu);
    // Create the intent used to resolve which actions
    // should appear in the menu.
    Intent intent = new Intent();
    intent.setData(MoonBaseProvider.CONTENT_URI);
    intent.addCategory(Intent.CATEGORY_SELECTED_ALTERNATIVE);
}
```
