To learn more about the Auto Backup service for configuring what data your application should or should not back up, and for the commands to test out this functionality with the SimplePreferences application, see http://d.android.com/preview/backup/index.html.

# Summary

In this chapter, you learned about the variety of different ways to store and manage application data that is available on the Android platform. The method you use depends on what kind of data you need to store. With these skills, you are well on your way to leveraging one of the more powerful and unique features of Android. Use shared preferences to store simple application data, such as strings and numbers, in a persistent manner. You can also use the PreferenceActivity or PreferenceFragment class to simplify the creation of user preference screens within your application that use the standard look and feel of the platform on which your application is running. You learned how to use Preference headers for displaying your application preferences in either a single-pane or two-pane layout. In addition, you learned that you can perform a full data backup and restore for users when your application targets Android Marshmallow and newer.

# Quiz Questions

+   1. What are the different data types supported as preference-setting values?
+   2. True or false: You use the getPreferences() method to retrieve the private preferences of a specific Activity.
+   3. What is the directory on the Android file system that stores application Preference XML files?
+   4. What are the common Preference attributes that most preferences should set?
+   5. What is the method call for accessing the Preference resource file from within a PreferenceFragment?
+   6. What is the <application> attribute for configuring Auto Backup for your applications that target Android Marshmallow and future versions?

# Exercises

+   1. Using information gathered from the Android documentation, write a simple code snippet demonstrating how you would configure a preference item to launch an Activity instead of a setting screen.
+   2. Using the Android documentation, determine the SharedPreferences method call for listening for preference changes.
+   3. Using the SimpleUserPrefs and UserPrefsHeaders applications, modify the code to display only the <preference-headers> list on large screens in two-pane mode.