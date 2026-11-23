
private int measure(int measureSpec) {
    int result = 0;

    // Decode the measurement specifications.
    int specMode = MeasureSpec.getMode(measureSpec);
    int specSize = MeasureSpec.getSize(measureSpec);

    if (specMode == MeasureSpec.UNSPECIFIED) {
        // Return a default size of 200 if no bounds are specified.
        result = 200;
    } else {
        // As you want to fill the available space
        // always return the full available bounds.
        result = specSize;
    }

    return result;
}

- 3. Create two new resource files that store the colors and text strings you'll use to draw the compass.

- 3.1. Create the text string resource res/values/strings.xml.

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">Compass</string>
    <string name="cardinal_north">N</string>
    <string name="cardinal_east">E</string>
    <string name="cardinal_south">S</string>
    <string name="cardinal_west">W</string>
</resources>
```

- 3.2. Create the color resource res/values/colors.xml.

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="background_color">#FF5555</color>
    <color name="marker_color">#AFFFFFF</color>
    <color name="text_color">#AFFFFFF</color>
</resources>
```

- 4. Now return to the CompassView class. Add a new property to store the displayed bearing, and create get and set methods for it.

```
private float bearing;

public void setBearing(float _bearing) {
    bearing = _bearing;
}
public float getBearing() {
    return bearing;
}
```

- 5. Next, return to the initCompassView method and get references to each resource created in Step 3. Store the string values as instance variables, and use the color values to create new class-scoped Paint objects. You'll use these objects in the next step to draw the compass face.

```
private Paint markerPaint;
private Paint textPaint;
private Paint circlePaint;
private String northString;
private String eastString;
private String southString;
private String westString;
private int textHeight;

protected void initCompassView() {
    setFocusable(true);

    circlePaint = new Paint(Paint.ANTI_ALIAS_FLAG);
    circlePaint.setColor(r.getColor(R.color.background_color));
    circlePaint.setStyle(Paint.Style.FILL_AND_STROKE);

    Resources r = this.getResources();
    northString = r.getString(R.string.cardinal_north);
    eastString = r.getString(R.string.cardinal_east);
    southString = r.getString(R.string.cardinal_south);
    westString = r.getString(R.string.cardinal_west);

    textPaint = new Paint(Paint.ANTI_ALIAS_FLAG);
    textPaint.setColor(r.getColor(R.color.text_color));

    textHeight = (int)textPaint.measureText("YY");

    markerPaint = new Paint(Paint.ANTI_ALIAS_FLAG);
    markerPaint.setColor(r.getColor(R.color.marker_color));
}
```

- 6. The final step is drawing the compass face using the String and Paint objects you created in Step 5. The following code snippet is presented with only limited commentary. You can find more detail about drawing on the Canvas and using advanced Paint effects in Chapter 15.

- 6.1. Start by overriding the onDraw method in the CompassView class.
- @Override
- protected void onDraw(Canvas canvas) {

- 6.2. Find the center of the control, and store the length of the smallest side as the compass's radius.
- int px = getMeasuredWidth() / 2;
- int py = getMeasuredHeight() / 2;
- int radius = Math.min(px, py);

- 6.3. Draw the outer boundary, and color the background of the compass face using the drawCircle method. Use the circlePaint object you created in Step 5.
- // Draw the background
- canvas.drawCircle(px, py, radius, circlePaint);

- 6.4. This compass displays the current heading by rotating the face so that the current direction is always at the top of the device. To achieve this, rotate the canvas in the opposite direction to the current heading.

```
// Rotate our perspective so that the 'top' is
// facing the current bearing.
canvas.save();
canvas.rotate(-bearing, px, py);
```

- 6.5. All that's left is to draw the markings. Rotate the canvas through a full rotation, drawing markings every 15 degrees and the abbreviated direction string every 45 degrees.

```
int textWidth = (int)textPaint.measureText("W");
int cardinalX = px-textWidth/2;
int cardinalY = py-radius+textHeight;

// Draw the marker every 15 degrees and text every 45.
// Draw a marker.
for (int i = 0; i < 24; i++) {
    // Draw a marker.
    canvas.drawLine(px, py-radius, px, py-radius+10, markerPaint);
    canvas.save();
    canvas.translate(0, textHeight);

    // Draw the cardinal points
    if (i % 6 == 0) {
        String dirString = "";
        switch (i) {
        case(0) : {
            dirString = northString;
            int arrowY = 2*textHeight;
            canvas.drawLine(px, arrowY, px-5, 3*textHeight, markerPaint);
            canvas.drawLine(px, arrowY, px+5, 3*textHeight, markerPaint);
            break;
        }
        case(6) : dirString = eastString; break;
        case(12) : dirString = southString; break;
        case(18) : dirString = westString; break;
        }
        canvas.drawText(dirString, cardinalX, cardinalY, textPaint);
    }
    else if (i % 3 == 0) {
        // Draw the text every alternate 45deg
        String angleString = String.valueOf(i*15);
        float angleTextWidth = textPaint.measureText(angle);
        int angleTextX = (int) (px-angleTextWidth/2);
        int angleTextY = py-radius+textHeight;
        canvas.drawText(angle, angleTextX, angleTextY, textPaint);
    }
    canvas.restore();
    canvas.rotate(15, px, py);
}
canvas.restore();
```

- 7. To view the compass, modify the main.xml layout resource and replace the TextView reference with your new CompassView. This process is explained in more detail in the next section.

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    >
    <com.paad.compass.CompassView
        android:id="@+id/compassView"
        android:layout_width="fill_parent"
        android:layout_height="fill_parent"
        />
</LinearLayout>
```

- 8. Run the Activity, and you should see the CompassView displayed. See Chapter 14 to learn how to bind the CompassView to the device's compass.

All code snippets in this example are part of the Chapter 4 Compass project, available for download at Wrox.com.

## Using Custom Controls

Having created your own custom Views, you can use them within code and layouts as you would any other View. Listing 4-15 shows you how to override the onCreate method in order to add the CompassView, created in the preceding example, to an Activity.

### LISTING 4-15: Using a custom View

```
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    CompassView cv = new CompassView(this);
    setContentView(cv);
    cv.setBearing(43);
}
```

To use the same control within a layout resource, specify the fully qualified class name when you create a new node in the layout definition, as shown in the following XML snippet.

```
<com.paad.compass.CompassView
    android:id="@+id/compassView"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    />
```

You can inflate the layout and get a reference to the CompassView as usual, using the following code:

```
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main);
    CompassView cv = (CompassView)this.findViewById(R.id.compassView);
    cv.setBearing(43);
}
```

## DRAWABLE RESOURCES

In Chapter 3 you were introduced to the resources framework and shown how to externalize your application resources and include alternative assets for different hardware platforms.

In this section you will be introduced to several new types of Drawables resources — including shapes and transformative and composite Drawables — and be shown how to use these resources to create user interfaces that are independent of screen size and resolution.

All of these resources can be defined and manipulated in code, but in this section we will focus on how to create these Drawables using XML.

> The resources framework, described in Chapter 3, which can be used to define alternative resources for different hardware devices, can be used for all the XML Drawables described in this section.

### Shapes, Colors, and Gradients

Android includes a number of simple Drawable resource types that can be defined entirely in XML. These include the ColorDrawable, shapeDrawable, and GradientDrawable classes. These resources are stored in the res/drawable folder, and can then be identified in code by their lower-case XML filenames.

If these Drawables are defined in XML, and you specify their attributes using density-independent pixels, the run time will smoothly scale them. Like vector graphics, these Drawables can be scaled dynamically to display correctly and without scaling artifacts regardless of screen size, resolution, or pixel density. The notable exceptions to this rule are Gradient Drawables, which require a gradient radius defined in pixels.

As you will see later in this chapter, you can use these Drawables in combination with transformative Drawables and composite Drawables. Together, they can result in dynamic, scalable UI elements that require fewer resources and will appear crisp on any screen.

### Color Drawable

A ColorDrawable, the simplest of the XML-defined Drawables, lets you specify an image asset based on a single solid color. Color Drawables are defined as XML files using the `<color>` tag in the Drawable resources folder. Listing 4-16 shows the XML for a solid red Color Drawable.

### LISTING 4-16: A solid red Drawable resource

```
<?xml version="1.0" encoding="utf-8"?>
<color xmlns:android="http://schemas.android.com/apk/res/android"
    android:color="#FF0000" />
```

### Shape Drawable

Shape Drawable resources let you define simple primitive shapes by defining their dimensions, background, and stroke/outline using the `<shape>` tag.
