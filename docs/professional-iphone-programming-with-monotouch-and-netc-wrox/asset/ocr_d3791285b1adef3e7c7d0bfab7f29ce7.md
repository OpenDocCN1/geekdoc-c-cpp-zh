# UISLIDER

The UISlider displays a horizontal bar, called a track, which represents a finite range of values. The current value is shown by the position of an indicator, or thumb. A user selects a value by sliding the thumb along the track. You can customize the appearance of both the track and the thumb:

+   > MinValue: The minimum value that the control will display.
+   > MaxValue: The maximum value that the control will display.
+   > MinValueImage: Contains the image that is drawn on the side of the slider representing the minimum value.
+   > MaxValueImage: Contains the image that is drawn on the side of the slider representing the maximum value.

Figure 3-11 shows the UISlider options in Interface Builder.

The following shows the code using these properties and creating a delegate for when the value is updated.

```
```swift
// UISlider outlet is named slider
slider.MinValue = 0.0f;
slider.MaxValue = 10.0f;
slider.SetValue(10.0f, false);
slider.ValueChanged += delegate(object sender, EventArgs e) {
    Console.WriteLine("New Value: " + slider.Value);
};
```
```

# UIACTIVITYINDICATORVIEW

The UIActivityIndicatorView displays an element that provides user feedback on the progress of a task or process with an unknown duration (to show the progress of a task with known duration, use UIProgressView instead). As long as the task or process continues, the activity indicator spins. A user does not interact with an activity indicator. The following is a list of properties that are most frequently used with the UIActivityIndicatorView.

+   > HidesWhenStopped: A Boolean value that determines whether or not the control will display when it is not animated.
+   > ActivityIndicatorViewStyle: Use the UIActivityIndicatorViewStyle enum to choose Gray, White, or WhiteLarge.

Figure 3-12 shows the UIActivityIndicatorView options in Interface Builder.

The following code uses these properties and to start and stop the animation:

```
```swift
// UIActivityIndicatorView outlet is named activity
activity.ActivityIndicatorViewStyle = UIActivityIndicatorViewStyle.WhiteLarge;
activity.HidesWhenStopped = true;
activity.StartAnimating();
// Do Something
activity.StopAnimating();
```
```