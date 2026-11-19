We insert the data in the database found at the ContactsContract.Data.CONTENT_URI path. We use a call to getContentResolver().applyBatch() to apply all three ContentProvider operations at once using the ContentResolver associated with our Activity.

**Tip**
At this point, you might be wondering how the structure of the data can be determined. The best way is to thoroughly examine the documentation for the specific content provider with which you want to integrate your application.

# Updating Records

Inserting data isn't the only change you can make. You can update one or more rows as well. The following block of code shows how to update data within a content provider. In this case, we update a phone number field for a specific contact.

```
String selection = ContactsContract.Data.DISPLAY_NAME + " = ? AND * +
ContactsContract.Data.MIMETYPE + " = ? AND " +
ContactsContract.CommonDataKinds.Phone.TYPE + " = ? ?";
```

```
String[] selectionArgs = new String[] {
    "Ian Droid",
    ContactsContract.CommonDataKinds.Phone.CONTENT_ITEM_TYPE,
    String.valueOf(ContactsContract.CommonDataKinds.Phone.TYPE_WORK)
};
```

```
ArrayList<ContentProviderOperation> ops =
    new ArrayList<ContentProviderOperation>();
```

```
ContentProviderOperation.Builder op =
    ContentProviderOperation.newUpdate(ContactsContract.Data.CONTENT_URI);
    op.withSelection(selection, selectionArgs);
    op.withValue(ContactsContract.CommonDataKinds.Phone.NUMBER, "6501234567");
    ops.add(op.build());
```

```
getContentResolver().applyBatch(ContactsContract.AUTHORITY, ops);
```

Again, we use the ContentProviderOperation class to create an ArrayList of operations that update a record in the Contacts database on the device—in this case, the phone