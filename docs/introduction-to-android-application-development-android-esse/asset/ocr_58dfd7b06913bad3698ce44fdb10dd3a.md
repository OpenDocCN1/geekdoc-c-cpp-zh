+   - The onCreate() callback method is called when a Fragment is first being created.
+   - The onCreateView() callback method is called when the user interface layout, or View hierarchy, associated with the Fragment should be created.
+   - The onActivityCreated() callback method will inform the Fragment when its parent Activity class's onCreate() method has completed.
+   - The onStart() callback method is called when the Fragment's user interface becomes visible but is not yet active.
+   - The onResume() callback method makes the Fragment's user interface active for interaction after the Activity has resumed or the Fragment was updated using a FragmentTransaction.
+   - The onPause() callback method is called when the parent Activity is paused, or the Fragment is being updated by a FragmentTransaction. It indicates that the Fragment is no longer active or in the foreground.
+   - The onStop() callback method is called when the parent Activity is stopped, or the Fragment is being updated by a FragmentTransaction. It indicates the Fragment is no longer visible.
+   - The onDestroyView() callback method is called to clean up any user interface layout, or View hierarchy resources, associated with the Fragment.
+   - The onDestroy() callback method is called to clean up any other resources associated with the Fragment.
+   - The onDetach() callback method is called just before the Fragment is detached from the Activity class.

# Working with Special Types of Fragments

Recall from Chapter 8, “Positioning with Layouts,” that there are a number of special Activity classes for managing certain common types of user interfaces. For example, the ListActivity class simplifies the creation of an Activity that manages a ListView control. Similarly, the PreferenceActivity class simplifies the creation of an Activity to manage shared preferences. And as we saw in our news reader application example, we often want to use user interface controls such as ListView and WebView within our Fragment components.

Because fragments are meant to decouple this functionality from the Activity class, you’ll now find equivalent Fragment subclasses that perform this functionality instead. Some of the specialty Fragment classes you’ll want to familiarize yourself with include the following:

+   - ListFragment (android.app.ListFragment): Much like a ListActivity, this Fragment class hosts a ListView control.
+   - PreferenceFragment (android.preference.PreferenceFragment): Much like a PreferenceActivity, this Fragment class lets you easily manage user preferences.