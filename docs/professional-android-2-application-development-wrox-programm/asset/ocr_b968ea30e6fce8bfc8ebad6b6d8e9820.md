# Surfacing Search Results to the Quick Search Box

Android 1.6 (API Level 4) introduced the ability to serve your application search results through the universal Quick Search Box widget.

The Quick Search Box is positioned prominently on the home screen, and the user can launch it at any time by pressing the hardware search key. By surfacing search results from your application through this mechanism you provide users with an additional access point to your application through live search results.

To serve your search results to the Quick Search Box, you must first implement search functionality within your application as described in the previous section.

To make your results available globally, modify the searchable.xml file that describes the application search metadata and add two new attributes as shown in Listing 10-24:

+   - `searchSettingsDescription` Used to describe your search results in the Settings menu.
+   - `includeInGlobalSearch` Set this to true to surface these results to the quick search box.

# LISTING 10-24: Adding your search result to the Quick Search Box

```
<searchable xmlns:android="http://schemas.android.com/apk/res/android"
    android:label="@string/app_name"
    android:searchSettingsDescription="@string/app_name"
    android:includeInGlobalSearch="true"
    android:searchSuggestAuthority="com.paad.provider.earthquake"
    android:searchSuggestIntentAction="android.intent.action.VIEW"
    />
```

Note that your search results will not automatically be surfaced directly to the Quick Search Box. To avoid the possibility of misuse, adding new search providers requires users to opt-in.

To add new Quick Search Box search providers, use the system settings. Navigate to Settings > Search > Searchable Items and tick the check boxes alongside each provider you wish to enable.

> Because result surfacing in the Quick Search Box is strictly opt-in, you should consider notifying your users that this additional functionality is available.

# Adding Search to the Earthquake Example

In the following example you'll add search functionality to the Earthquake project, and make sure results are available from the home-screen Quick Search Box.

+   1. Start by adding two new string resources to the strings.xml file in the res/values folder. One will be the name used to identify the earthquake search results; the other will be a description of what they represent.
+   
+   `<string name="search_label">Earthquakes</string>`
+   `<string name="search_description">Earthquake locations</string>`