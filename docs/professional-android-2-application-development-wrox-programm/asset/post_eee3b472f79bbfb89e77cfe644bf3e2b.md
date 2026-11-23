
```
android:pivotY="50%"
android:startOffset="500"
android:duration="500" />
<alpha
android:fromAlpha="1.0"
android:toAlpha="0.0"
android:startOffset="500"
android:duration="500" />
</set>
```

As you can see, it's generally both easier and more intuitive to create your animation sequences using an external animation resource.

## Applying Tweened Animations

Animations can be applied to any View by calling its startAnimation method and passing in the Animation or Animation Set to apply.

Animation sequences will run once and then stop, unless you modify this behavior using the setRepeatMode and setRepeatCount methods on the Animation or Animation Set. You can force an animation to loop or repeat in reverse by setting the repeat mode of RESTART or REVERSE respectively. Setting the repeat count controls the number of times the animation will repeat.

Listing 15-14 shows an Animation that repeats indefinitely.

```java
myAnimation.setRepeatMode(Animation.RESTART);
myAnimation.setRepeatCount(Animation.INFINITE);
myView.startAnimation(myAnimation);
```

## Using Animation Listeners

The AnimationListener lets you create an event handler that's fired when an animation begins or ends. This lets you perform actions before or after an animation has completed, such as changing the View contents or chaining multiple animations.

Call setAnimationListener on an Animation object, and pass in a new implementation of AnimationListener, overriding onAnimationEnd, onAnimationStart, and onAnimationRepeat as required.

Listing 15-15 shows the basic implementation of an Animation Listener.

```java
myAnimation.setAnimationListener(new AnimationListener() {
    public void onAnimationEnd(Animation _animation) {
        // TODO Do something after animation is complete.
    }

    public void onAnimationRepeat(Animation _animation) {
        // TODO Do something when the animation repeats.
    }

    public void onAnimationStart(Animation _animation) {
        // TODO Do something when the animation starts.
    }
});
```

## Animated Sliding User Interface Example

In this example, you'll create a new Activity that uses an Animation to smoothly change the content of the user interface based on the direction pressed on the D-pad.

- 1. Start by creating a new ContentSlider project featuring a ContentSlider Activity.

```java
package com.paad.contentslider;

import android.app.Activity;
import android.view.KeyEvent;
import android.os.Bundle;
import android.view.animation.Animation;
import android.view.animation.Animation.AnimationListener;
import android.view.animation.AnimationUtils;
import android.widget.TextView;

public class ContentSlider extends Activity {
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.main);
    }
}
```

- 2. Next, modify the main.xml layout resource. It should contain a single TextView with the text bold, centered, and relatively large.

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent">
    <TextView
        android:id="@+id/myTextView"
        android:layout_width="fill_parent"
        android:layout_height="fill_parent"
        android:gravity="center"
        android:textStyle="bold"
        android:textSize="30sp"
        android:text="CENTER"
        android:editable="false"
        android:singleLine="true"
        android:layout_margin="10dp" />
</LinearLayout>
```

- 3. Then create a series of animations that slide the current View out-of, and the next View into, the frame for each direction: left, right, up, and down. Each animation should have its own file.

### 3.1. Create slide_bottom_in.xml.

```xml
<set xmlns:android="http://schemas.android.com/apk/res/android"
     android:interpolator="@android:anim/accelerate_interpolator">
    <translate
        android:fromYDelta="100%p"
        android:toYDelta="0"
        android:duration="700" />
</set>
```

### 3.2. Create slide_bottom_out.xml.

```xml
<set xmlns:android="http://schemas.android.com/apk/res/android"
     android:interpolator="@android:anim/accelerate_interpolator">
    <translate
        android:fromYDelta="0"
        android:toYDelta="100%p"
        android:duration="700" />
</set>
```

### 3.3. Create slide_top_in.xml.

```xml
<set xmlns:android="http://schemas.android.com/apk/res/android"
     android:interpolator="@android:anim/accelerate_interpolator">
    <translate
        android:fromYDelta="-100%p"
        android:toYDelta="0"
        android:duration="700" />
</set>
```

### 3.4. Create slide_top_out.xml.

```xml
<set xmlns:android="http://schemas.android.com/apk/res/android"
     android:interpolator="@android:anim/accelerate_interpolator">
    <translate
        android:fromYDelta="0"
        android:toYDelta="-100%p"
        android:duration="700" />
</set>
```

### 3.5. Create slide_left_in.xml.

```xml
<set xmlns:android="http://schemas.android.com/apk/res/android"
     android:interpolator="@android:anim/accelerate_interpolator">
    <translate
        android:fromXDelta="-100%p"
        android:toXDelta="0"
        android:duration="700" />
</set>
```

### 3.6. Create slide_left_out.xml.

```xml
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android"
    android:interpolator="@android:anim/accelerate_interpolator">
    <translate
        android:fromXDelta="0"
        android:toXDelta="-100%p"
        android:duration="700" />
</set>
```

### 3.7. Create slide_right_in.xml.

```xml
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android"
    android:interpolator="@android:anim/accelerate_interpolator">
    <translate
        android:fromXDelta="100%p"
        android:toXDelta="0"
        android:duration="700" />
</set>
```

### 3.8. Create slide_right_out.xml.

```xml
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android"
    android:interpolator="@android:anim/accelerate_interpolator">
    <translate
        android:fromXDelta="0"
        android:toXDelta="100%p"
        android:duration="700" />
</set>
```

- 4. Return to the ContentSlider Activity and get references to the Text View and each of the animations you created in Step 3.

```java
Animation slideInLeft;
Animation slideOutLeft;
Animation slideInRight;
Animation slideOutRight;
Animation slideInTop;
Animation slideOutTop;
Animation slideInBottom;
Animation slideOutBottom;
TextView myTextView;

@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main);

    slideInLeft = AnimationUtils.loadAnimation(this,
            R.anim.slide_left_in);
    slideOutLeft = AnimationUtils.loadAnimation(this,
            R.anim.slide_left_out);
    slideInRight = AnimationUtils.loadAnimation(this,
            R.anim.slide_right_in);
    slideOutRight = AnimationUtils.loadAnimation(this,
            R.anim.slide_right_out);
    slideInTop = AnimationUtils.loadAnimation(this,
            R.anim.slide_top_in);
    slideOutTop = AnimationUtils.loadAnimation(this,
            R.anim.slide_top_out);
    slideInBottom = AnimationUtils.loadAnimation(this,
            R.anim.slide_bottom_in);
    slideOutBottom = AnimationUtils.loadAnimation(this,
            R.anim.slide_bottom_out);
    myTextView = (TextView) findViewById(R.id.myTextView);
}
```

Each screen transition consists of two animations chained together: sliding out the old text before sliding in the new text. Rather than create multiple Views, you can change the value of the View once it’s “off screen” before sliding it back in from the opposite side.

- 5. Create a new method that applies a slide-out animation and waits for it to complete before modifying the text and initiating the slide-in animation.

```java
private void applyAnimation(Animation _out,
                            Animation _in,
                            String _newText) {
    final String text = _newText;
    final Animation in = _in;

    // Ensure the text stays out of screen when the slide-out
    // animation has completed.
    _out.setFillAfter(true);

    // Create a listener to wait for the slide-out
    // animation to complete.
    _out.setAnimationListener(new AnimationListener() {
        public void onAnimationEnd(Animation _animation) {
            // Change the text
            myTextView.setText(text);
            // Slide it back in to view
            myTextView.startAnimation(in);
        }

        public void onAnimationRepeat(Animation _animation) {}
        public void onAnimationStart(Animation _animation) {}
    });

    // Apply the slide-out animation
    myTextView.startAnimation(_out);
}
```

- 6. The text displayed can represent nine positions. To keep track of the current location, create an enum for each position and an instance variable to track it.

```java
TextPosition textPosition = TextPosition.Center;
enum TextPosition {
    UpperLeft, Top, UpperRight,
    Left, Center, Right,
    LowerLeft, Bottom, LowerRight
};
```
