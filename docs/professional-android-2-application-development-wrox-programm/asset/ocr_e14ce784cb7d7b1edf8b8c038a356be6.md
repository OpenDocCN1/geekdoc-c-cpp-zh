# LISTING 5-30 (continued)

```
Date currentTime = new Date(java.lang.System.currentTimeMillis());
String dateString = sdf.format(currentTime);
AlertDialog timeDialog = (AlertDialog)dialog;
timeDialog.setMessage(dateString);
break;
}
```

Once you’ve overridden these methods you can display the dialogs by calling showDialog as shown below. Pass in the identifier for the dialog you wish to display, and Android will create (if necessary) and prepare the dialog before displaying it.

```
showDialog(TIME_DIALOG);
```

As well as providing improved resource use, this technique lets your Activity handle the persistence of state information within Dialogs. Any selection or data input (such as item selection and text entry) will be persisted between displays of each Dialog instance.

# CREATING AN EARTHQUAKE VIEWER

In the following example you’ll create a tool that uses a USGS earthquake feed to display a list of recent earthquakes.

> You will return to this earthquake application several times, first in Chapters 6 and 7 to save preferences and share the earthquake data with a Content Provider, and again in Chapters 8 and 9 to add mapping support and to move the earthquake updates into a Service.

In this example you’ll create a list-based Activity that connects to an earthquake feed and displays the location, magnitude, and time of the earthquakes it contains. You’ll use an Alert Dialog to provide a details window that includes a linkified Text View with a link to the USGS web site.

+   1. Start by creating an Earthquake project featuring an Earthquake Activity. Modify the main.xml layout resource to include a List View control—be sure to name it so you can reference it from the Activity code.

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
android:orientation="vertical"
android:layout_width="fill_parent"
android:layout_height="fill_parent"
<listView
android:id="@+id/earthquakeListView"
android:layout_width="fill_parent"
android:layout_height="wrap_content"
/>
</LinearLayout>
```