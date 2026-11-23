# Live Folder Content Providers

Any Content Provider can provide the data displayed within a Live Folder. Live Folders use a standard set of column names:

+   - `LiveFolders._ID` A unique identifier used to indicate which item was selected if a user clicks the Live Folder list.
+   - `LiveFolders.NAME` The primary text, displayed in a large font. This is the only required column.
+   - `LiveFolders.DESCRIPTION` A longer descriptive field in a smaller font, displayed beneath the name column.
+   - `LiveFolders.IMAGE` An image displayed at the left of each item.

When displayed, a Live Folder will use these column names to extract data from your Content Provider for display.

Rather than renaming your Content Provider to suit the requirements of Live Folders, you should apply a projection that maps the required column names to columns used within your existing Content Provider, as shown in Listing 10-15.

![](bbox=[0.62, 0.11, 0.93, 0.47])

# LISTING 10-15: Creating a projection to support a Live Folder

```
final HashMap<String, String> liveFolderProjection =
    new HashMap<String, String>();
liveFolderProjection.put(LiveFolders._ID,
    LiveFolders._ID + " AS " +
    LiveFolders._ID);
liveFolderProjection.put(LiveFolders.NAME,
    LiveFolders.NAME + " AS " +
    LiveFolders.NAME);
liveFolderProjection.put(LiveFolders.DESCRIPTION,
    LiveFolders.DESCRIPTION + " AS " +
    LiveFolders.DESCRIPTION);
liveFolderProjection.put(LiveFolders.IMAGE,
    LiveFolders.IMAGE + " AS " +
    LiveFolders.IMAGE);

SQLiteQueryBuilder qb = new SQLiteQueryBuilder();
qb.setTables(MY_TABLES);
qb.setProjectionMap(LIVE_FOLDER_PROJECTION);
```

Only the ID and name columns are required; the image and description columns can be used or left unmapped as required.