```
```swift
func changeStartButton() {
    if paused {
        timerStartPauseButton.setTitle("Paused", forState: .Normal)
        timerStartPauseButton.setTitleColor(UIColor.redColor(), forState: .Normal)
        timerStartPauseButton.clipsToBounds = true
        timerStartPauseButton.layer.cornerRadius =
        timerStartPauseButton.frame.size.width/2
        timerStartPauseButton.layer.borderWidth = 1
        timerStartPauseButton.layer.borderColor = UIColor.redColor().CGColor
    } else {
        timerStartPauseButton.setTitle("Start", forState: .Normal)
        timerStartPauseButton.setTitleColor(UIColor.greenColor(), forState: .Normal)
        timerStartPauseButton.clipsToBounds = true
        timerStartPauseButton.layer.cornerRadius =
        timerStartPauseButton.frame.size.width/2
        timerStartPauseButton.layer.borderWidth = 1
        timerStartPauseButton.layer.borderColor = UIColor.greenColor().CGColor
    }
    paused = !paused
}
```
```