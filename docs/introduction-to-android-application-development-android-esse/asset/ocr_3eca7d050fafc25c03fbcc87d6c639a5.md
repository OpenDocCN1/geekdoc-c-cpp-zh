![](bbox=[0.18, 0.1, 0.88, 0.23])

Figure C.11 Using the Device Monitor LogCat logging pane with a custom filter.

and assert. When selected, only log entries for that level of severity and worse will display. You can filter the LogCat results to show just search results by using the search entry field, which fully supports regular expressions. Search terms can be limited in scope with prefixes, such as text:, to limit the following term to just the log message text. You can also save filters to display only the LogCat information associated with particular attributes. You can use the plus (+) button to add a saved filter and show only log entries matching a tag, message, process ID, name, or log level. The strings for each attribute filter can also be Java-style regular expressions. For example, suppose your application does this:

```
public static final String DEBUG_TAG = "MyFirstAppLogging";
Log.i(DEBUG_TAG,
    "In the onCreate() method of the MyFirstAndroidAppActivity Class.");
```

You can create a LogCat filter using the plus button ( ). Name the filter and set the log tag to the string matching your debug tag:

MyFirstAppLogging

The LogCat pane with the resulting filters is shown in Figure C.11.

# Summary

In this appendix, you have learned many valuable features that Device Monitor provides. Device Monitor can be launched from within Android Studio or from the command-line. You learned that Device Monitor provides tools for monitoring your application’s performance while running on an emulator or a device. You also learned that Device Monitor allows you to interact directly with the file system of an emulator or a device. You should also feel comfortable interacting with an emulator or device, performing actions such as phone calls, SMS, taking screenshots, or even logging application data.