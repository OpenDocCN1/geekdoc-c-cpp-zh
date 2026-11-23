```
package com.paad.earthquake;

import android.content.*;
import android.database.Cursor;
import android.database.SQLException;
import android.database.sqlite.SQLiteOpenHelper;
import android.database.sqlite.SQLiteDatabase;
import android.database.sqlite.SQLiteQueryBuilder;
import android.net.Uri;
import android.text.TextUtils;
import android.util.Log;

public class EarthquakeProvider extends ContentProvider {
	@Override
	public boolean onCreate() {
	}

	@Override
	public String getType(Uri url) {
	}

	@Override
	public Cursor query(Uri url, String[] projection, String selection,
								String[] selectionArgs, String sort) {
	}

	@Override
	public Uri insert(Uri _url, ContentValues _initialValues) {
	}

	@Override
	public int delete(Uri url, String where, String[] whereArgs) {
	}

	@Override
	public int update(Uri url, ContentValues values,
								String where, String[] wArgs) {
	}
}
```

+   2. Publish the URI for this provider. This URI will be used to access this Content Provider from within other application components via the ContentResolver.

```
public static final Uri CONTENT_URI =
	Uri.parse("content://com.paad.provider.earthquake/earthquakes*");
```

+   3. Create the database that will be used to store the earthquakes. Within the EarthquakeProvider create a new SQLiteDatabase instance and expose public variables that describe the column names and indexes. Include an extension of SQLiteOpenHelper to manage database creation and version control.

```
// The underlying database
private SQLiteDatabase earthquakeDB;
```