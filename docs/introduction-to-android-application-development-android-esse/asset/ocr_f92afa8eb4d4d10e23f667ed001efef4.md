onRatingChange() method is called after the change is complete, usually when the user lifts a finger—that is, while the user is dragging across the stars to make a rating, this method isn't called. It is called only when the user stops pressing the control.

# Showing Time Passage with the Chronometer

Sometimes you want to show time passing instead of incremental progress. In this case, you can use the Chronometer control as a timer (see Figure 7.9, near the bottom). This might be useful if it's the user who is taking time doing some task or playing a game where some action needs to be timed. The Chronometer control can be formatted with text, as shown in this XML layout resource definition:

```
<Chronometer
    android:id="@+id/Chronometer01*"
    android:layout_width="wrap_content*"
    android:layout_height="wrap_content*"
    android:format="Time: %s"/>
```

You can use the Chronometer object's format attribute to put text around the time that displays. A Chronometer won't show the passage of time until its start() method is called. To stop it, simply call its stop() method. Finally, you can change the time from which the timer is counting—that is, you can set it to count from a particular time in the past instead of from the time it was started. You call the setBase() method to do this.

**Tip**

The Chronometer uses the elapsedRealtime() method's time base. Passing android.os.SystemClock.elapsedRealtime() in to the setBase() method starts the Chronometer control at 0.

In this next code example, the timer is retrieved from the View by its resource identifier. We then check its base value and reset it to 0. Finally, we start the timer counting up from there.

```
final Chronometer timer = (Chronometer)findViewById(R.id.Chronometer01);
long base = timer.getBase();
Log.d(ViewsMenu.debugTag, "base = " + base);
timer.setBase(0);
timer.start();
```

**Tip**

You can listen for changes to the Chronometer by implementing the Chronometer.OnChronometerTickListener interface.