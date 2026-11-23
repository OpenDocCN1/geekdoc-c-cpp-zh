4. Finally, make a change to the refreshEarthquakes method so that it loads the saved earthquakes from the provider after clearing the array, but before adding any new quakes received.

```
private void refreshEarthquakes() {
  [ ... exiting refreshEarthquakes method ... ]

  // Clear the old earthquakes
  earthquakes.clear();
  loadQuakesFromProvider();

  [ ... exiting refreshEarthquakes method ... ]
}
```

All code snippets in this example are part of the Chapter 7 Todo List 3 project, available for download at Wrox.com.

# NATIVE ANDROID CONTENT PROVIDERS

Android exposes several native databases using Content Providers.

You can access these Content Providers directly using the techniques described earlier in this chapter. Alternatively, the android.provider package includes classes that can simplify access to many of the most useful providers, including:

+   > Browser Use the browser Content Provider to read or modify bookmarks, browser history, or web searches.
+   > CallLog View or update the call history, including both incoming and outgoing calls, together with missed calls and call details like caller ID and call durations.
+   > ContactsContract Use the Contacts Contract provider to retrieve, modify, or store your contacts' details. This Content Provider replaces the Contact Content Provider.
+   > MediaStore The Media Store providers centralized, managed access to the multimedia on your device, including audio, video, and images. You can store your own multimedia within the media store and make it globally available, as shown in Chapter 11.
+   > Settings You can access the device's preferences using the Settings provider. You can view most system settings and modify some of them. More usefully, the android.provider.Settings class includes a collection of Intent actions that can be used to open the appropriate settings screen to let users modify their own settings.
+   > UserDictionary Access (or add to) the user defined words added to the dictionary for use in IME predictive text input.

You should use these native Content Providers wherever possible to ensure your application integrates seamlessly with other native and third-party applications.

While a detailed description of how to use each of these helpers is beyond the scope of this chapter, the following sections describe how to use the Media Store and Contacts Contract Content Provider.