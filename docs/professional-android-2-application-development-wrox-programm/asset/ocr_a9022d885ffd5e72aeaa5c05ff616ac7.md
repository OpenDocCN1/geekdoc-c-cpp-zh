```
LISTING 3-8: Overriding the application life cycle handlers

public class MyApplication extends Application {
  private static MyApplication singleton;

  // Returns the application instance
  public static MyApplication getInstance() {
    return singleton;
  }

  @Override
  public final void onCreate() {
    super.onCreate();
    singleton = this;
  }

  @Override
  public final void onTerminate() {
    super.onTerminate();
  }

  @Override
  public final void onLowMemory() {
    super.onLowMemory();
  }

  @Override
  public final void onConfigurationChanged(Configuration newConfig) {
    super.onConfigurationChanged(newConfig);
  }
}
```

# A CLOSER LOOK AT ANDROID ACTIVITIES

To create user interface screens you extend the Activity class, using Views to provide the UI and allow user interaction.

Each Activity represents a screen (similar to a Form) that an application can present to its users. The more complicated your application, the more screens you are likely to need.

Create a new Activity for every screen you want to display. Typically this includes at least a primary interface screen that handles the main UI functionality of your application. This primary interface is often supported by secondary Activities for entering information, providing different perspectives on your data, and supporting additional functionality. To move between screens start a new Activity (or return from one).

Most Activities are designed to occupy the entire display, but you can also create Activities that are semitransparent or floating.