+   1. Create a new Compass project that will contain your new Compass View, and create an Activity to display it. Now create a new CompassView class that extends View. Create constructors that will allow the View to be instantiated either in code or through inflation from a resource layout. Add a new initCompassView method that will be used to initialize the control and call it from each constructor.

```
package com.paad.compass;

import android.content.Context;
import android.graphics.*;
import android.graphics.drawable.*;
import android.view.*;
import android.util.AttributeSet;
import android.content.res.Resources;

public class CompassView extends View {
	public CompassView(Context context) {
	super(context);
	initCompassView();
	}

	public CompassView(Context context, AttributeSet attrs) {
	super(context, attrs);
	}

	public CompassView(Context context,
					 AttributeSet attrs,
					 int defStyle) {
	super(context, attrs, defStyle);
	initCompassView();
	}

	protected void initCompassView() {
	setFocusable(true);
	}
}
```

+   2. The compass control should always be a perfect circle that takes up as much of the canvas as this restriction allows. Override the onMeasure method to calculate the length of the shortest side, and use setMeasuredDimension to set the height and width using this value.

```
@Override
protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
	// The compass is a circle that fills as much space as possible.
	// Set the measured dimensions by figuring out the shortest boundary.
	// int width or height.
	int measuredWidth = measure(widthMeasureSpec);
	int measuredHeight = measure(heightMeasureSpec);

	int d = Math.min(measuredWidth, measuredHeight);

	setMeasuredDimension(d, d);
}
```