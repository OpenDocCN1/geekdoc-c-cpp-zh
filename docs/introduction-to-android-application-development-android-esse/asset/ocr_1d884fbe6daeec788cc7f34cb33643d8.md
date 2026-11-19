# # Other Valuable User Interface Controls

Android has a number of other ready-to-use user interface controls to incorporate into your applications. This section is dedicated to introducing the RatingBar and various time controls, such as the Chronometer, DigitalClock, TextClock, and AnalogClock.

# ## Displaying Rating Data with RatingBar

Although the SeekBar is useful for allowing a user to set a value, such as the volume, the RatingBar has a more specific purpose: showing ratings or getting a rating from a user. By default, this ProgressBar uses the star paradigm, with five stars by default. A user can drag across this horizontally to set a rating. A program can set the value as well. However, the secondary indicator cannot be used because it is already used internally by this particular control.

Here is an example of an XML layout resource definition for a RatingBar with four stars:

```
```xml
<RatingBar
    android:id="@+id/ratebar1"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:numStars="4"
    android:stepSize="0.25" />
```
```

This layout definition for a RatingBar demonstrates setting both the number of stars and the increment between each rating value. Figure 7.9 (center) illustrates how the RatingBar behaves. In this layout definition, a user can choose any rating value between 0 and 4.0, in increments of 0.25, the stepSize value. For instance, users could set a value of 2.25. This is visualized for users, by default, with the stars partially filled.

Although the value is indicated to the user visually, you might still want to show its numeric representation. You can do this by implementing the onRatingChanged() method of the RatingBar.OnRatingBarChangeListener class, as shown here:

```
```java
RatingBar rate = (RatingBar) findViewById(R.id.ratebar1);
rate.setOnRatingBarChangeListener(new RatingBar.OnRatingBarChangeListener() {
    public void onRatingChanged(RatingBar ratingBar,
        float rating, boolean fromTouch) {
        ((TextView) findViewById(R.id.rating_text))
            .setText("Rating: " + rating);
    }
});
```
```

The preceding example shows how to register the listener. When the user selects a rating using the control, a TextView is set to the numeric rating the user entered. One interesting thing to note is that, unlike the SeekBar, the implementation of the