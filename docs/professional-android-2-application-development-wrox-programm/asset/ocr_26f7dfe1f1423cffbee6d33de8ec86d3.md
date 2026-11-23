+   2. Next, create a new XML resources folder, res/xml. Create a new searchable.xml file which will define the metadata for your Earthquake search results provider. Specify the strings from Step 1 as the label and description values. Specify the Earthquake Content Provider's authority and set the includeInGlobalSearch attribute to true.

```
```xml
<searchable xmlns:android="http://schemas.android.com/apk/res/android"
    android:label="@string/app_name"
    android:searchSettingsDescription="@string/app_name"
    android:includeInGlobalSearch="true"
    android:searchSuggestAuthority="com.paad.provider.earthquake"
    android:searchSuggestIntentAction="android.intent.action.VIEW"/>
</searchable>
```
```

+   3. Open the Earthquake Content Provider. Start by adding a new SEARCH_URI static constant that you can use to execute a search within the application.

```
```java
public static final Uri SEARCH_URI =
        Uri.parse("content://com.paad.provider.earthquake/" +
                SearchManager.SUGGEST_URI_PATH_QUERY);
```
```

+   4. Now create a new Projection that will be used to supply search results.

```
```java
private static final HashMap<String, String> SEARCH_PROJECTION_MAP;
static {
    SEARCH_PROJECTION_MAP = new HashMap<String, String>();
    SEARCH_PROJECTION_MAP.put(SearchManager.SUGGEST_COLUMN_TEXT_1, KEY_DETAILS +
            " AS " + SearchManager.SUGGEST_COLUMN_TEXT_1);
    SEARCH_PROJECTION_MAP.put("_id", KEY_ID +
            " AS " + "_id");
}
```
```

+   5. Now modify the UriMatcher to include search queries.

```
```java
private static int SEARCH = 3;
static {
    uriMatcher = new UriMatcher(UriMatcher.NO_MATCH);
    uriMatcher.addURI("com.paad.provider.earthquake", "earthquakes*", QUAKES);
    uriMatcher.addURI("com.paad.provider.earthquake", "earthquakes/#", QUAKE_ID);
    uriMatcher.addURI("com.paad.provider.earthquake",
            SearchManager.SUGGEST_URI_PATH_QUERY, SEARCH);
    uriMatcher.addURI("com.paad.provider.earthquake",
            SearchManager.SUGGEST_URI_PATH_QUERY + "/*", SEARCH);
    uriMatcher.addURI("com.paad.provider.earthquake",
            SearchManager.SUGGEST_URI_PATH_SHORTCUT, SEARCH);
    uriMatcher.addURI("com.paad.provider.earthquake",
            SearchManager.SUGGEST_URI_PATH_SHORTCUT + "/*", SEARCH);
}
```
```

+   6. Modify the getType method to return the appropriate MIME type for search results.

```
```java
@Override
public String getType(Uri uri) {
    switch (uriMatcher.match(uri)) {
```
```