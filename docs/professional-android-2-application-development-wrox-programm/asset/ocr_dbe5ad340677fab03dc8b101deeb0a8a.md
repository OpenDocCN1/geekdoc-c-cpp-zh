home screen or App Widgets described in Chapter 10) — terms you're probably familiar with if you've previously done any GUI development.

The ViewGroup class is an extension of View designed to contain multiple Views. Generally, View Groups are used either to construct atomic reusable components or to manage the layout of child Views. View Groups that perform the latter function are generally referred to as layouts.

Because all visual elements derive from View, you will likely see both widget and control used interchangeably with View.

You were already introduced to a layout and two native Views — the LinearLayout, a ListView, and a TextView — when you created the to-do list example in Chapter 2.

In the following sections you'll learn how to put together increasingly complex UIs, starting with the Views available in the SDK, before learning how to extend them, build your own compound controls, and create your own custom Views from scratch.

# Creating Activity User Interfaces with Views

A new Activity starts with a temptingly empty screen onto which you place your user interface. To assign the user interface, call setContentView, passing in the View instance, or layout resource, to display. Because empty screens aren't particularly inspiring, you will almost always use setContentView to assign an Activity's user interface when overriding its onCreate handler.

The setContentView method accepts either a layout resource ID (as described in Chapter 3) or a single View instance. This lets you define your user interface either in code or using the preferred technique of external layout resources.

Using layout resources decouples your presentation layer from the application logic, providing the flexibility to change the presentation without changing code. This makes it possible to specify different layouts optimized for different hardware configurations, even changing them at run time based on hardware changes (such as screen orientation).

Listing 4-1 shows how to set the user interface for an Activity using an external layout resource. You can get references to the Views used within a layout with the findViewById method. This example assumes that main.xml exists in the project's res/layout folder.

```
LISTING 4-1: Inflating an Activity layout

#Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    setContentView(R.layout.main);

    TextView myTextView = (TextView) findViewById(R.id.myTextView);
}
```

If you prefer the more traditional approach, you can construct the user interface in code. Listing 4-2 shows how to assign a new TextView as the user interface.