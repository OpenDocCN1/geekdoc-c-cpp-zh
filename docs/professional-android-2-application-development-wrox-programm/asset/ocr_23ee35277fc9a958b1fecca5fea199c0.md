Listing 9-15 shows how to align a Toast to the bottom of the screen using the `setGravity` method.

# LISTING 9-15: Customizing a Toast

```
Context context = getApplicationContext();
String msg = "To the bride and groom!";
int duration = Toast.LENGTH_SHORT;
Toast toast = Toast.makeText(context, msg, duration);
int offsetX = 0;
int offsetY = 0;
toast.setGravity(Gravity.BOTTOM, offsetX, offsetY);
toast.show();
```

When a text message just isn’t going to get the job done, you can specify a custom View or layout to use a more complex, or maybe visual, display. Using `setView` on a Toast object, you can specify any View (including a layout) to display using the transient message window mechanism.

For example, Listing 9-16 displays a layout, containing the `CompassView` widget from Chapter 4 along with a `TextView`, to be displayed as a Toast.

# LISTING 9-16: Using Views to customize Toasts

```
Context context = getApplicationContext();
String msg = "Cheers!";
int duration = Toast.LENGTH_LONG;
Toast toast = Toast.makeText(context, msg, duration);
Toast.setGravity(Gravity.TOP, 0, 0);
LinearLayout ll = new LinearLayout(context);
ll.setOrientation(LinearLayout.VERTICAL);
TextView myTextView = new TextView(context);
CompassView cv = new CompassView(context);
myTextView.setText(msg);
int lHeight = LinearLayout.LayoutParams.FILL_PARENT;
int lWidth = LinearLayout.LayoutParams.WRAP_CONTENT;
ll.addView(cv, new LinearLayout.LayoutParams(lHeight, lWidth));
ll.addView(myTextView, new LinearLayout.LayoutParams(lHeight, lWidth));
ll.setPadding(40, 50, 0, 50);
toast.setView(ll);
toast.show();
```