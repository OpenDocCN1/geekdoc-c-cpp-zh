know what class should be notified when changes take place on our table, and the answer is this class right here:

Click here to view code image

```
studySessionTable.delegate = self
studySessionTable.dataSource = self
```

In our initializer we also set the default time left to be whatever we decided it should be.

The next step is to fill in the missing method that we are calling changeStartButton(). Add this method to your ViewController class:

Click here to view code image

```
func changeStartButton() {
    if paused {
    timerStartPauseButton.setTitle("Paused", forState: .Normal)
    timerStartPauseButton.setTitleColor(UIColor.redColor(), forState:
    .Normal)
    timerStartPauseButton.clipsToBounds = true
    timerStartPauseButton.layer.cornerRadius =
    timerStartPauseButton.frame.size.width/2
    timerStartPauseButton.layer.borderWidth = 1
    timerStartPauseButton.layer.borderColor = UIColor.redColor().CGColor
    } else {
    timerStartPauseButton.setTitle("Start", forState: .Normal)
    timerStartPauseButton.setTitleColor(UIColor.greenColor(), forState:
    .Normal)
    timerStartPauseButton.clipsToBounds = true
    timerStartPauseButton.layer.cornerRadius =
    timerStartPauseButton.frame.size.width/2
    timerStartPauseButton.layer.borderWidth = 1
    timerStartPauseButton.layer.borderColor =
    UIColor.greenColor().CGColor
    }
    paused = !paused
}
```

This method has a lot of code, but what it does is simple. If the timer is paused, we set the button text to be “Paused,” we set the button to be red, we set the button to be circular, and we set a border to be red as well. We do the same thing if it is not paused, except the button text is “Start” and the button and its border are green. We are duplicating the look of the iPhone timer button and its perfectly circular appearance. It also changes from red to green when paused and not paused. Adding clipsToBounds helps make a nice-looking button and keeps the contents of this view in its own bounds. Play around with these numbers and settings to get your own desired effect.

The next step is to update our Start/Pause button when it gets tapped. We already have a method that gets called when it gets tapped, so let’s take a look at that method and write the code needed to start the timer. We may still have an error in our code about not adopting a protocol for the data source, which we will fix in a few lines from now. Update your timerStartStopTapped method as follows:

Click here to view code image

```
@IBAction func startStopTapped(sender: AnyObject) {
    if paused {
    timer = NSTimer
    .scheduledTimerWithTimeInterval
```