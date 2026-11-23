```
String action = getIntent().getAction();
if (LiveFolders.ACTION_CREATE_LIVE_FOLDER.equals(action))
    setResult(RESULT_OK, createLiveFolderIntent(this));
else
    setResult(RESULT_CANCELED);
finish();
)
```

+   8. Add the EarthquakeLiveFolder Activity to the application manifest, including an Intent Filter for the action android.intent.action.CREATE_LIVE_FOLDER:

```
<activity android:name=".EarthquakeLiveFoldersEarthquakeLiveFolder"
    android:label="All Earthquakes">
    <intent-filter>
        <action android:name="android.intent.action.CREATE_LIVE_FOLDER"/>
    </intent-filter>
</activity>
```

Figure 10-5 shows the earthquake Live Folder open on the home screen.

![](bbox=[0.62, 0.36, 0.93, 0.71])

FIGURE 10-5

You could expand this example by using the Earthquake Map Activity to display a specific quake when it's selected from the list.

Start by adding an Intent Filter to the Earthquake Map Activity that listens for View actions on earthquake Content Provider data described by the Intent created in Step 6. Then improve the Activity to retrieve the location of the selected quake and center the map to that point.

# ADDING SEARCH TO YOUR APPLICATIONS AND THE QUICK SEARCH BOX

With applications featuring large back-end databases and storing large volumes of data, the ability to search for information within an application is an increasingly important feature.

Android includes a framework to simplify searching within your Content Providers and surfacing the results using a consistent framework. This section explains how to add search functionality to your application using this search framework.

# Adding Search to Your Application

Most Android devices feature a hardware search key. Using this framework you can expose your application-specific search functionality whenever a user presses the search button. The search box will dynamically display search results as the user types a query.