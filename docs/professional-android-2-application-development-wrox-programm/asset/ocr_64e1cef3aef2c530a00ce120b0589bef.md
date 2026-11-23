In some cases your component may wish to perform some processing, or offer the user a choice, before passing the Intent on to an alternative component.

# Select a Contact Example

In this example you’ll create a new Activity that services ACTION_PICK for contact data. It displays each of the contacts in the contacts database and lets the user select one, before closing and returning the selected contact’s URI to the calling Activity.

> It’s worth noting that this example is somewhat contrived. Android already supplies an Intent Filter for picking a contact from a list that can be invoked by means of the content://contacts/people/ URI in an implicit Intent. The purpose of this exercise is to demonstrate the form, even if this particular implementation isn’t particularly useful.

+   1. Create a new ContactPicker project that includes a ContactPicker Activity:

```
package com.paad.contactpicker;

import android.app.Activity;
import android.content.Intent;
import android.database.Cursor;
import android.net.Uri;
import android.os.Bundle;
import android.provider.Contacts.People;
import android.view.View;
import android.widget.AdapterView;
import android.widget.ListAdapter;
import android.widget.SimpleCursorAdapter;
import android.widget.AdapterView.OnItemClickListener;
import android.widget.ArrayAdapter;

public class ContactPicker extends Activity {
	@Override
	public void onCreate(Bundle icicle) {
		super.onCreate(icicle);
		setContentView(R.layout.main);
	}
}
```

+   2. Modify the main.xml layout resource to include a single ListView control. This control will be used to display the contacts.

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
	android:orientation="vertical"
	android:layout_width="fill_parent"
	android:layout_height="fill_parent"
	>
	<ListView android:id="@+id/contactListView"
		android:layout_width="fill_parent"
		android:layout_height="wrap_content".
```