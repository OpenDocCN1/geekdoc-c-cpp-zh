The simple insert method will return a URI to the newly added record, while bulkInsert returns the number of successfully added rows.

Listing 7-14 shows how to use the insert and bulkInsert methods.

# LISTING 7-14: Inserting new rows into a Content Provider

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

# Deletes

To delete a single record, call delete on the Content Resolver, passing in the URI of the row you want to remove. Alternatively, you can specify a where clause to remove multiple rows. Both techniques are shown in Listing 7-15.

# LISTING 7-15: Deleting records from a Content Provider

```
ContentResolver cr = getContentResolver();

// Remove a specific row.
cr.delete(myRowUri, null, null);

// Remove the first five rows.
String where = "_id < 5";
cr.delete(MyProvider.CONTENT_URI, where, null);
```

# Updates

Content Provider row updates are made with the Content Resolver update method. The update method takes the URI of the target Content Provider, a ContentValues object that maps column names to updated values, and a where clause that indicates which rows to update.

When the update is executed, every row matched by the where clause is updated using the specified Content Values, and the number of successful updates is returned as shown in Listing 7-16.