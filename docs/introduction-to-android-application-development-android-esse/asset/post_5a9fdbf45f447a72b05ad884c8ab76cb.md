
int centerY = view.getHeight();
int startRadius = view.getWidth();
int endRadius = 0;
Animator animation = ViewAnimationUtils.createCircularReveal(view,
        centerX, centerY, startRadius, endRadius);
```

```
animation.addListener(new AnimatorListenerAdapter() {
    @Override
    public void onAnimationEnd(Animator animation) {
        super.onAnimationEnd(animation);
        view.setVisibility(View.INVISIBLE);
        Card card = new Card();
        card.setId(getItemId(list_position));
        card.setListPosition(list_position);
        new DeleteCardTask().execute(card);
    }
});
```

```
animation.start();
}
```

```
private class DeleteCardTask extends AsyncTask<Card, Void, Card> {
```

```
@Override
protected Card doInBackground(Card... cards) {
    cardsData.delete(cards[0].getId());
    cardsList.remove(cards[0].getListPosition());
    return cards[0];
}
```

```
@Override
protected void onPostExecute(Card card) {
    super.onPostExecute(card);
    notifyItemRemoved(card.getListPosition());
}
}
```

The doInBackground() method of the DeleteCardTask calls the delete() method of the cardsData object and passes in the id of Card. Then the Card is removed from the cardsList object, and in the onPostExecute() method, the adapter is notified that an item has been removed by calling the notifyItemRemoved() method and passing in the list position of the Card that has been removed.

There is one last method to implement—the delete() method of the CardsData class. Here is that method:

```
public void delete(long cardId) {
    String whereClause = CardsDBHelper.COLUMN_ID + "=" + cardId;
    Log.d(DEBUG_TAG, "Delete position is " + String.valueOf(cardId));
    db.delete(CardsDBHelper.TABLE_CARDS, whereClause, null);
}
```

The delete() method of the CardsData class accepts an id of a Card, constructs a whereClause using that id, and then calls the delete() method on the cards table of the database, passing in the appropriate whereClause with the id of the Card to delete.

## Summary

You now have a full implementation of a database that provides permanent storage for your application. In this chapter, you learned how to create a database. You also learned how to access the database for querying, inserting, updating, and deleting items from it. In addition, you also learned how to update the SampleMaterial application so that Card data is stored in a database. Finally, you learned how to perform your database operations off of the main UI thread by performing the operations in the background with an AsyncTask so as not to block the UI when running these blocking operations. You should now be ready to implement simple SQLite databases in your own applications.

## Quiz Questions

- 1. What is the SQLiteDatabase method for creating a table?
- 2. What method provides access for reading and writing a database?
- 3. True or false: The async() method of an AsyncTask allows you to execute long-running operations off the main UI thread in the background.
- 4. True or false: The onAfterAsync() method of an AsyncTask allows you to execute UI methods after an AsyncTask completes.

## Exercises

- 1. Read through the "Saving Data in SQL Databases" training in the Android documentation found here: http://d.android.com/training/basics/data-storage/databases.html.
- 2. Read through the "SQLiteDatabase" SDK reference to learn more about how to utilize a SQLite database here: http://d.android.com/reference/android/database/sqlite/SQLiteDatabase.html.
- 3. Modify the SampleSQLite application to support the deletion of all items from the database with a single database operation.

## References and More Information

- Android Tools: "sqlite3":
- http://d.android.com/tools/help/sqlite3.html
- SQLite:
- http://www.sqlite.org/
- Command Line Shell For SQLite:
- http://www.sqlite.org/cli.html
- Android API Guides: "Content Providers":
- http://d.android.com/guide/topics/providers/content-providers.html
- Android SDK Reference regarding the application android.database.sqlite package:
- http://d.android.com/reference/android/database/sqlite/package-summary.html
- Android SDK Reference regarding the application AsyncTask class:
- http://d.android.com/reference/android/os/AsyncTask.html
- Android SDK Reference regarding the application ContentValues class:
- http://d.android.com/reference/android/content/ContentValues.html
- Android SDK Reference regarding the application SQLiteDatabase class:
- http://d.android.com/reference/android/database/sqlite/SQLiteDatabase.html
- Android SDK Reference regarding the application SQLiteOpenHelper class:
- http://d.android.com/reference/android/database/sqlite/SQLiteOpenHelper.html
- Android SDK Reference regarding the application Cursor class:
- http://d.android.com/reference/android/database/Cursor.html

## Leveraging Content Providers

Applications can access data within other applications on the Android system through content provider interfaces and can expose internal application data to other applications by becoming a content provider. Content providers are the way applications can access user information, including contact data, images, audio and video on the device, and much more. In this chapter, we take a look at some of the content providers available on the Android platform and what you can do with them.

> **Warning**
> Always run content provider code on test devices, not on your personal devices. It is very easy to accidentally wipe out all of the Contacts database or other types of data on your devices. Consider this fair warning because we discuss operations such as how to query (generally safe) and modify (not so safe) various types of device data in this chapter.

### Exploring Android's Content Providers

Android devices ship with a number of built-in applications, many of which expose their data as content providers. Your application can access content provider data from a variety of sources. You can find the content providers included with Android in the package android.provider. Table 17.1 lists some useful content providers in this package. Now let’s look at some of the most popular and official content providers in more detail.

> **Tip**
> The code examples provided in this chapter use the CursorLoader class for performing cursor queries on a background thread using the loadInBackground() method. This prevents your application from blocking on the UI thread when performing cursor queries. This approach has replaced the older Activity class method managedQuery() for performing cursor queries that block the UI thread and this method is officially deprecated. If you are targeting devices earlier than Honeycomb, you’ll want to import the CursorLoader class from the Android Support Package using android.support.v4.content.CursorLoader rather than importing the class from android.content.CursorLoader.

| Provider | Purpose |
|---|---|
| AlarmClock | Set alarms within the Alarm Clock application (API Level 9) |
| CalendarContract | Calendar and event information (API Level 14) |
| CallLog | Send and received calls |
| ContactsContract | Phone contact database or phonebook (API Level 5) |
| DocumentsProvider | Read and write access for files on disk or in the cloud (API Level 19) |
| MediaStore | Audio/visual data on the phone and external storage |
| SearchRecentSuggestions | Search suggestions appropriate to the application |
| Settings | System-wide device settings and preferences |
| Telephony | SMS and MMS phone operation data (API Level 19) |
| UserDictionary | A dictionary of user-defined words for use with predictive text input (API Level 3) |
| VoicemailContract | A single unified place for the user to manage voicemail content from different sources (API Level 14) |

#### Using the MediaStore Content Provider

You can use the MediaStore content provider to access media on the phone and on external storage devices. The primary types of media you can access are audio, images, and video. You can access these different types of media through their respective content provider classes under android.provider.MediaStore.

Most of the MediaStore classes allow full interaction with the data. You can retrieve, add, and delete media files from the device. There are also a handful of helper classes that define the most common data columns, data columns that can be requested.

Table 17.2 lists some commonly used classes you can find under android.provider.MediaStore.

| Class | Purpose |
|---|---|
| Audio.Albums | Manages audio files organized by album |
| Audio.Artists | Manages audio files organized by artist |
| Audio.Genres | Manages audio files belonging to a particular genre |
| Audio.Media | Manages audio files on the device |
| Audio.Playlists | Manages audio files that are part of a particular playlist |
| Audio.Radio | Manages audio files related to radio (API Level 21) |
| Files | Lists all media files (API Level 11) |
| Images.Media | Manages image files on the device |
| Images.Thumbnails | Retrieves thumbnails for the image files |
| Video.Media | Manages video files on the device |
| Video.Thumbnails | Retrieves thumbnails for the video files (API Level 5) |
