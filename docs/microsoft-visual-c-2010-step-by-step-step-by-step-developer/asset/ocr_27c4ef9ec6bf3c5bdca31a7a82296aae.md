14. In the ClockWindow constructor, add the statements shown next in bold. These statements add the methods that start and stop the clocks to the delegates exposed by the Controller class.

```
public ClockWindow()
{
    InitializeComponent();

    localClock = new LocalClock(localTimeDisplay);
    londonClock = new EuropeanClock(londonTimeDisplay);
    newYorkClock = new AmericanClock(newYorkTimeDisplay);
    tokyoClock = new JapaneseClock(tokyoTimeDisplay);

    controller.StartClocks += localClock.StartLocalClock;
    controller.StartClocks += londonClock.StartEuropeanClock;
    controller.StartClocks += newYorkClock.StartAmericanClock;
    controller.StartClocks += tokyoClock.StartJapaneseClock;

    controller.StopClocks += localClock.StopLocalClock;
    controller.StopClocks += londonClock.StopEuropeanClock;
    controller.StopClocks += newYorkClock.StopAmericanClock;
    controller.StopClocks += tokyoClock.StopJapaneseClock;
}
```

15. In the startClick method, invoke the StartClocks delegate of the controller object, disable the Start button, and enable the Stop button, like this:

```
private void startClick(object sender, RoutedEventArgs e)
{
    controller.StartClocks();
    start.IsEnabled = false;
    stop.IsEnabled = true;
}
```

Remember that when you invoke a delegate, all the methods attached to that delegate run. In this case, the call to StartClocks will call the start method of each of the clocks.

Many WPF controls expose the Boolean property IsEnabled. By default, controls are enabled when you add them to a form. This means that you can click them and they will do something. However, in this application, the IsEnabled property of the Stop button is set to false because it does not make sense to try and stop the clocks until they have been started. The last two statements in this method disable the Start button and enable the Stop button.

16. In the stopClick method, call the StopClocks delegate of the controller object, enable the Start button, and disable the Stop button:

```
private void stopClick(object sender, RoutedEventArgs e)
{
    controller.StopClocks();
    start.IsEnabled = true;
    stop.IsEnabled = false;
}
```

17. On the Debug menu, click Start Without Debugging.