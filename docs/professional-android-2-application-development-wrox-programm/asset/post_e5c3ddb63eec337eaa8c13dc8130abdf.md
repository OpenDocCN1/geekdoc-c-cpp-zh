
Override the getType method to return a String that uniquely describes your data type. The type returned should include two forms, one for a single entry and another for all the entries, following these forms:

- Single item vnd.<companyname>.cursor.item/<contenttype>
- All items vnd.<companyname>.cursor.dir/<contenttype>

Listing 7-12 shows how to override the getType method to return the correct MIME type based on the URI passed in.

```
LISTING 7-12: Returning a Content Provider MIME type

@Override
public String getType(Uri _uri) {
    switch(sMatcher.match(_uri)) {
        case ALLROWS: return "vnd.paad.cursor.dir/myprovidercontent";
        case SINGLE_ROW: return "vnd.paad.cursor.item/myprovidercontent";
        default: throw new IllegalArgumentException("Unsupported URI: " + _uri);
    }
}
```

## Registering Your Provider

Once you have completed your Content Provider, it must be added to the application manifest.

Use the authorities tag to specify its base URI, as shown in the following XML snippet.

```
<provider android:name="MyProvider"
android:authorities="com.paad.provider.myapp" />
```

## USING CONTENT PROVIDERS

The following sections introduce the ContentResolver class, and how to use it to query and transact with a Content Provider.

### Introducing Content Resolvers

Each application Context includes a ContentResolver instance, accessible using the getContentResolver method.

```
ContentResolver cr = getContentResolver();
```

The ContentResolver includes a number of methods to modify and query Content Providers. Each method accepts a URI that specifies the Content Provider to interact with.

A Content Provider's URL is its *authority* as defined by its manifest node. An authority URI is an arbitrary string, so most Content Providers include a public CONTENT_URI property to publish that authority. Content Providers usually expose two forms of URI, one for requests against all data, and another that specifies only a single row. The form for the latter appends /<rowID> to the general CONTENT_URI.

### Querying for Content

Content Provider queries take a form very similar to that of database queries. Query results are returned as Cursors over a result set, like databases, in the same way as described previously in this chapter.

You can extract values from the result Cursor using the same techniques described within the database section on “Extracting Results from a Cursor.”

Using the query method on the ContentResolver object, pass in:

- The URI of the Content Provider data you want to query.
- A projection that lists the columns you want to include in the result set.
- A where clause that defines the rows to be returned. You can include ? wildcards that will be replaced by the values passed into the selection argument parameter.
- An array of selection argument strings that will replace the ?s in the where clause.
- A string that describes the order of the returned rows.

Listing 7-13 shows how to use a Content Resolver to apply a query to a Content Provider:

```
ContentResolver cr = getContentResolver();
// Return all rows
Cursor allRows = cr.query(MyProvider.CONTENT_URI, null, null, null, null);
// Return all columns for rows where column 3 equals a set value
// and the rows are ordered by column 5.
String where = KEY_COL3 + "=" + selectedValue;
String order = KEY_COL5;
Cursor someRows = cr.query(MyProvider.CONTENT_URI,
null, where, null, order);
```

You'll see more examples of querying for content later in this chapter when the native Android Content Providers are introduced.

### Adding, Updating, and Deleting Content

To perform transactions on Content Providers, use the delete, update, and insert methods on the ContentResolver object.

#### Inserts

The Content Resolver offers two methods for inserting new records into your Content Provider — insert and bulkInsert. Both methods accept the URI of the item-type you’re adding; where the former takes a single new ContentValues object, the latter takes an array. The simple insert method will return a URI to the newly added record, while bulkInsert returns the number of successfully added rows.

Listing 7-14 shows how to use the insert and bulkInsert methods.

**LISTING 7-14: Inserting new rows into a Content Provider**

```
// Get the Content Resolver
ContentResolver cr = getContentResolver();

// Create a new row of values to insert.
ContentValues newValues = new ContentValues();

// Assign values for each row.
newValues.put(COLUMN_NAME, newValue);
// ... Repeat for each column ...

Uri myRowUri = cr.insert(MyProvider.CONTENT_URI, newValues);

// Create a new row of values to insert.
ContentValues[] valueArray = new ContentValues[5];

// TODO: Create an array of new rows
int count = cr.bulkInsert(MyProvider.CONTENT_URI, valueArray);
```

#### Deletes

To delete a single record, call delete on the Content Resolver, passing in the URI of the row you want to remove. Alternatively, you can specify a where clause to remove multiple rows. Both techniques are shown in Listing 7-15.

**LISTING 7-15: Deleting records from a Content Provider**

```
ContentResolver cr = getContentResolver();

// Remove a specific row.
cr.delete(myRowUri, null, null);

// Remove the first five rows.
String where = "_id < 5";
cr.delete(MyProvider.CONTENT_URI, where, null);
```

#### Updates

Content Provider row updates are made with the Content Resolver update method. The update method takes the URI of the target Content Provider, a ContentValues object that maps column names to updated values, and a where clause that indicates which rows to update.

When the update is executed, every row matched by the where clause is updated using the specified Content Values, and the number of successful updates is returned as shown in Listing 7-16.

**LISTING 7-16: Updating records in a Content Provider**

```
// Create a new row of values to insert.
ContentValues newValues = new ContentValues();

// Create a replacement map, specifying which columns you want to
// update, and what values to assign to each of them.
newValues.put(COLUMN_NAME, newValue);

// Apply the first 5 rows.
String where = "_id < 5";

getContentResolver().update(MyProvider.CONTENT_URI, newValues, where, null);
```

### Accessing Files in Content Providers

Content Providers represent files as fully qualified URIs rather than as raw file blobs. To insert a file into a Content Provider, or access a saved file, use the Content Resolvers openOutputStream or openInputStream methods respectively. The process for storing a file is shown in Listing 7-17.

**LISTING 7-17: Adding files to Content Providers**

```
// Insert a new row into your provider, returning its unique URI.
Uri uri = getContentResolver().insert(MyProvider.CONTENT_URI, newValues);

try {
    // Open an output Stream using the new row's URI.
    OutputStream outStream = getContentResolver().openOutputStream(uri);
    // Compress your bitmap and save it into your provider.
    sourceBitmap.compress(Bitmap.CompressFormat.JPEG, 50, outStream);
}
catch (FileNotFoundException e) {
```

## CREATING AND USING AN EARTHQUAKE CONTENT PROVIDER

Having created an application that features a list of earthquakes, you have an excellent opportunity to share this information with other applications.

By exposing this data through a Content Provider you make it possible for yourself, and others, to create new applications based on earthquake data without having to duplicate network traffic and the associated XML parsing.

### Creating the Content Provider

1. First open the Earthquake project and create a new EarthquakeProvider class that extends ContentProvider. Include stubs to override the onCreate, getType, query, insert, delete, and update methods.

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

2. Publish the URI for this provider. This URI will be used to access this Content Provider from within other application components via the ContentResolver.

```
public static final Uri CONTENT_URI =
	Uri.parse("content://com.paad.provider.earthquake/earthquakes*");
```

3. Create the database that will be used to store the earthquakes. Within the EarthquakeProvider create a new SQLiteDatabase instance and expose public variables that describe the column names and indexes. Include an extension of SQLiteOpenHelper to manage database creation and version control.

```
// The underlying database
private SQLiteDatabase earthquakeDB;
```
