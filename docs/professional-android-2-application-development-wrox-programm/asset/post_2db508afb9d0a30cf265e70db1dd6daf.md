
## LISTING 4-2: Creating a UI layout in code

![](img/5eb9f29342b60beb1c2227e9ed685767_121_0.png)

```
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    TextView myTextView = new TextView(this);
    setContentView(myTextView);

    myTextView.setText("Hello, Android!");
}
```

The setContentView method accepts a single View instance; as a result, you have to use layouts to add multiple controls to your Activity.

## The Android Widget Toolbox

Android supplies a toolbox of standard Views to help you create simple interfaces. By using these controls (and modifying or extending them as necessary), you can simplify your development and provide consistency between applications.

The following list highlights some of the more familiar toolbox controls:

- TextView A standard read-only text label. It supports multiline display, string formatting, and automatic word wrapping.
- EditText An editable text entry box. It accepts multiline entry, word-wrapping, and hint text.
- ListView A View Group that creates and manages a vertical list of Views, displaying them as rows within the list. The simplest List View displays the toString value of each object in an array, using a Text View for each item.
- Spinner A composite control that displays a Text View and an associated List View that lets you select an item from a list to display in the textbox. It's made from a Text View displaying the current selection, combined with a button that displays a selection dialog when pressed.
- Button A standard push-button.
- CheckBox A two-state button represented by a checked or unchecked box.
- RadioButton A two-state grouped button. A group of these presents the user with a number of binary options of which only one can be enabled at a time.
- ViewFlipper A View Group that lets you define a collection of Views as a horizontal row in which only one View is visible at a time, and in which transitions between visible views are animated.
- QuickContactBadge Displays a badge showing the image icon assigned to a contact you specify using a phone number, name, e-mail address, or URI. Clicking the image will display the quick contact bar, which provides shortcuts for contacting the selected contact — including calling, sending an SMS, e-mail, and IM.

This is only a selection of the widgets available. Android also supports several more advanced View implementations, including date-time pickers, auto-complete input boxes, maps, galleries, and tab sheets. For a more comprehensive list of the available widgets, head to http://developer.android.com/guide/tutorials/views/index.html

It's only a matter of time before you, as an innovative developer, encounter a situation in which none of the built-in controls meets your needs. Later in this chapter you'll learn how to extend and combine the existing controls and how to design and create entirely new widgets from scratch.

## INTRODUCING LAYOUTS

Layout managers (more generally just called layouts) are extensions of the ViewGroup class used to position child controls for your UI. Layouts can be nested, letting you create arbitrarily complex interfaces using a combination of layouts.

The Android SDK includes some simple layouts to help you construct your UI. It's up to you to select the right combination of layouts to make your interface easy to understand and use.

The following list includes some of the more versatile layout classes available:

- FrameLayout The simplest of the Layout Managers, the Frame Layout simply pins each child view to the top left corner. Adding multiple children stacks each new child on top of the one before, with each new View obscuring the last.

- LinearLayout A Linear Layout aligns each child View in either a vertical or a horizontal line. A vertical layout has a column of Views, while a horizontal layout has a row of Views. The Linear Layout manager enables you to specify a “weight” for each child View that controls the relative size of each within the available space.

- RelativeLayout The most flexible of the native layouts, the Relative Layout lets you define the positions of each child View relative to the others and to the screen boundaries.

- TableLayout The Table Layout lets you lay out Views using a grid of rows and columns. Tables can span multiple rows and columns, and columns can be set to shrink or grow.

- Gallery A Gallery Layout displays a single row of items in a horizontally scrolling list.

The Android documentation describes the features and properties of each layout class in detail, so rather than repeat it here, I’ll refer you to http://developer.android.com/guide/topics/ui/layout-objects.html

Later in this chapter you’ll also learn how to create compound controls (widgets made up of several interconnected Views) by extending these layout classes.

## Using Layouts

The preferred way to implement layouts is by using XML as external resources. A layout XML must contain a single root element. This root node can contain as many nested layouts and Views as necessary to construct an arbitrarily complex screen.

Listing 4-3 shows a simple layout that places a TextView above an EditText control using a vertical LinearLayout.

## LISTING 4-3: Simple Linear Layout in XML

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent">
    <TextView
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:text="Enter Text Below" />
    <EditText
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:text="Text Goes Here!" />
</LinearLayout>
```

Note that for each of the layout elements, the constants `wrap_content` and `fill_parent` are used rather than an exact height or width in pixels. These constants are the simplest, and most powerful, technique for ensuring your layouts are screen-size and resolution independent.

The `wrap_content` constant will set the size of a View to the minimum required to contain the contents it displays (such as the height required to display a wrapped text string). The `fill_parent` constant expands the View to fill the available space within the parent View (or screen).

In Listing 4-3, the layout is set to fill the entire screen, while both text-based Views are asked to fill the full available width. Their height is restricted to that required by the text being displayed.

Later in this chapter you'll learn how to set the minimum height and width for your own controls, as well as further best practices for resolution independence.

Implementing layouts in XML decouples the presentation layer from the View and Activity code. It also lets you create hardware-specific variations that are dynamically loaded without requiring code changes.

When preferred, or required, you can implement layouts in code. When you're assigning Views to layouts in code, it's important to apply `LayoutParameters` using the `setLayoutParams` method, or by passing them in to the `addView` call, as shown in Listing 4-4.

## LISTING 4-4: Simple LinearLayout in code

```
LinearLayout ll = new LinearLayout(this);
ll.setOrientation(LinearLayout.VERTICAL);

TextView myTextView = new TextView(this);
EditText myEditText = new EditText(this);

myTextView.setText("Enter Text Below");
myEditText.setText("Text Goes Here");

int lHeight = LinearLayout.LayoutParams.FILL_PARENT;
int lWidth = LinearLayout.LayoutParams.WRAP_CONTENT;

ll.addView(myTextView, new LinearLayout.LayoutParams(lHeight, lWidth));
ll.addView(myEditText, new LinearLayout.LayoutParams(lHeight, lWidth));
setContentView(ll);
```

## Optimizing Layouts

Inflating layouts into your Activities is an expensive process. Each additional nested layout and View can have a dramatic impact on the performance and seamlessness of your applications.

In general, it's good practice to keep your layouts as simple as possible, but also to avoid needing to inflate an entirely new layout for small changes to an existing one.

The following points include some best practice guidelines for creating efficient layouts. Note that they are not exhaustive.

- Avoid unnecessary nesting: Don't put one layout within another unless it is necessary. A Linear Layout within a Frame Layout, both of which are set to FILL_PARENT, does nothing but add extra time to inflate. Look for redundant layouts, particularly if you've been making significant changes to an existing layout.

- Avoid using too many Views: Each additional View in a layout takes time and resources to inflate. A layout shouldn't ever include more than 80 Views or the time taken to inflate it becomes significant.

- Avoid deep nesting: As layouts can be arbitrarily nested, it's easy to create complex, deeply nested hierarchies. While there is no hard limit, it's good practice to restrict nesting to fewer than 10 levels.

It's important that you optimize your layout hierarchies to reduce inefficiencies and eliminate unnecessary nesting.

To assist you, the Android SDK includes the layoutopt command line tool. Call layoutopt, passing in the name of the layout resource (or a resource folder) to have your layouts analyzed and to receive recommendations for fixes and improvements.

## CREATING NEW VIEWS

The ability to extend existing Views, assemble composite controls, and create unique new Views lets you implement beautiful user interfaces optimized for your application's workflow. Android lets you subclass the existing View toolbox or implement your own View controls, giving you total freedom to tailor your UI to optimize the user experience.
