```
<action android:name="com.paad.earthquake.QUAKES_REFRESHED" />
<intent-filter>
<meta-data
    android:name="android.appwidget_provider"
    android:resource="@xml/earthquake_widget_info"
/>
</receiver>
```

Your widget will now update once per day, and every time the Earthquake Service performs a lookup.

To enhance the Earthquake Widget, consider how you could Layered Drawables within an Image View to indicate the magnitude of the earthquake being shown. Figure 10-3 shows one possibility.

# INTRODUCING LIVE FOLDERS

Live Folders are a unique and powerful means by which your applications can expose data from their Content Providers directly on the home screen. They provide dynamic shortcuts to information stored in your application.

When added, a Live Folder is represented on the home screen as a shortcut icon. Selecting the icon will open the Live Folder, as shown in Figure 10-4. This figure shows a Live Folder open on an Android home screen, in this case the starred contacts list.

![](bbox=[0.58, 0.18, 0.88, 0.55])

FIGURE 10-3

> To add a Live Folder to the home screen, long-press a piece of empty space and select Folders. You will be presented with a list of available Live Folders; click one to select and add. Once it is added, click to open the Live Folder, and long-press to move the shortcut.

# Creating Live Folders

Live Folders are a combination of two things: a Content Provider that returns the data required to populate a Live Folder in a standard format, and an Activity that returns an Intent used to generate the Live Folder.

To create a new Live Folder you need to define:

+   > An Activity responsible for creating and configuring the Live Folder by generating and returning a specially formatted Intent
+   > A Content Provider that provides the items to be displayed using the correct column names

Each Live Folder item can display up to three pieces of information: an icon, a title, and a description.