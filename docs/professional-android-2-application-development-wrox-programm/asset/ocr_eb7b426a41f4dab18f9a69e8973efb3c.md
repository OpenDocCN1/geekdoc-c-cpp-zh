```
@Override
public final void onCreate() {
    super.onCreate();
    singleton = this;
}
```

Once created, you must register your new Application class in the manifest's `<application>` node, as shown in the following snippet:

```
<application android:icon="@drawable/icon"
    android:name=".MyApplication">
    <... Manifest nodes ...>
</application>
```

Your Application implementation will be instantiated when your application is started. Create new state variables and global resources for access from within the application components:

```
MyObject value = MyApplication.getInstance().getGlobalStateValue();
MyApplication.getInstance().setGlobalStateValue(myObjectValue);
```

This is a particularly effective technique for transferring objects between your loosely coupled application components, or for maintaining application state or shared resources.

# Overriding the Application Life Cycle Events

The Application class also provides event handlers for application creation and termination, low available memory, and configuration changes (as described in the previous section).

By overriding these methods you can implement your own application-specific behavior for each of these circumstances:

+   - `onCreate` Called when the application is created. Override this method to initialize your application singleton and create and initialize any application state variables or shared resources.
+   - `onTerminate` Can be called when the application object is terminated. Note that there is no guarantee of this method handler's being called. If the application is terminated by the kernel in order to free resources for other applications, the process will be terminated without warning and without a call to the application object's `onTerminate` handler.
+   - `onLowMemory` Provides an opportunity for well-behaved applications to free additional memory when the system is running low on resources. This will generally only be called when background processes have already been terminated and the current foreground applications are still low on memory. Override this handler to clear caches or release unnecessary resources.
+   - `onConfigurationChanged` Unlike with Activities, your application object is not killed and restarted for configuration changes. Override this handler if it is necessary to handle configuration changes at an application level.

As shown in Listing 3-8, you must always call through to the superclass event handlers when overriding these methods.