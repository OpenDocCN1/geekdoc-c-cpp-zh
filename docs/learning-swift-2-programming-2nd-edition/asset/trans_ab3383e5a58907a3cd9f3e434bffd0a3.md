

```swift
public func ballHit(ball:Ball) {
    if ball.hit {
        return
    }
    ball.hit = true
    ball.runAction(SKAction.fadeAlphaTo(0.1, duration: 0.3))
}
```

```swift
public func removeHitBalls(removeMainBall:Bool = true) {
    for (i,ball) in balls.enumerate().reverse() {
        if ball.hit {
            ball.hit = false
            ball.removeFromParent()
            balls.removeAtIndex(i)
        }
    }
}

if mainBall != nil && removeMainBall{
    mainBall.removeFromParent()
    mainBall = nil
}
}
```

```swift
public func isGameOver() -> Bool {
if balls.count == 0 {
return true
}
return false
}
```

```swift
public func update() {
    if mainBall != nil {
        if mainBall.physicsBody!.resting {
            removeHitBalls(false)
        }
    }
}
```

```swift
override func update(currentTime: CFTimeInterval) {
    ballManager.update()
}
```

```swift
@IBOutlet var timerLabel: UILabel!
```

```swift
@IBOutlet var timerStartPauseButton: UIButton!
```

```swift
@IBAction func timerStartStopTapped(sender: AnyObject) {
}
```

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    studySessionTable.delegate = self
    studySessionTable.dataSource = self
    changeStartButton()
    timeLeft = defaultTimeLeft
}
```

```swift
class ViewController: UIViewController, UITableViewDelegate, UITableViewDataSource {
```

```swift
studySessionTable.delegate = self
studySessionTable.dataSource = self
```

```swift
func changeStartButton() {
    if paused {
        timerStartPauseButton.setTitle("Paused", forState: .Normal)
        timerStartPauseButton.setTitleColor(UIColor.redColor(), forState: .Normal)
        timerStartPauseButton.clipsToBounds = true
        timerStartPauseButton.layer.cornerRadius = timerStartPauseButton.frame.size.width/2
        timerStartPauseButton.layer.borderWidth = 1
        timerStartPauseButton.layer.borderColor = UIColor.redColor().CGColor
    } else {
        timerStartPauseButton.setTitle("Start", forState: .Normal)
        timerStartPauseButton.setTitleColor(UIColor.greenColor(), forState: .Normal)
        timerStartPauseButton.clipsToBounds = true
        timerStartPauseButton.layer.cornerRadius = timerStartPauseButton.frame.size.width/2
        timerStartPauseButton.layer.borderWidth = 1
        timerStartPauseButton.layer.borderColor = UIColor.greenColor().CGColor
    }
    paused = !paused
}
```

```swift
@IBAction func startStopTapped(sender: AnyObject) {
    if paused {
        timer = NSTimer.scheduledTimerWithTimeInterval(1,
        target: self,
        selector: Selector("timerTick:"),
        userInfo: nil,
        repeats: true)
    } else {
        timer.invalidate()
    }
    changeStartButton()
}
```

```swift
func timerTick(timer:NSTimer) {
    if --timeLeft > 0 {
        let seconds = Int(timeLeft % 60)
        let minutes = Int((timeLeft / 60) % 60)
        let strMinutes = minutes > 9 ? String(minutes) : "0" + String(minutes)
        let strSeconds = seconds > 9 ? String(seconds) : "0" + String(seconds)
        timerLabel.text = "\(strMinutes):\(strSeconds)"
    } else {
        timeLeft = defaultTimeLeft
        timerLabel.text = "00:00"
        timer.invalidate()
        changeStartButton()
        StudySessionManager.sharedInstance.sessions.insert(
            StudySession(
                createdAt:NSDate().timeIntervalSince1970,
                finishedAt:NSDate().timeIntervalSince1970
            )
            , atIndex: 0)
        studySessionTable.reloadData()
    }
}
```

```swift
import Foundation
class StudySessionManager {
    static let sharedInstance = StudySessionManager()
    var sessions = [StudySession]()
}
struct StudySession {
    var createdAt:NSTimeInterval
    var finishedAt:NSTimeInterval = 0
}
```

```swift
func tableView(tableView: UITableView,
    titleForHeaderInSection section: Int) -> String? {
    let sessionCount = StudySessionManager.sharedInstance.sessions.count
    var sessionsPlural = "s"
    if sessionCount == 1 {
        sessionsPlural = ""
    }
    return "\(sessionCount) study session\(sessionsPlural)"
}
```

```swift
func numberOfSectionsInTableView(tableView: UITableView) -> Int {
    return 1
}
```

```swift
func tableView(tableView: UITableView,
numberOfRowsInSection section: Int) -> Int {
    return StudySessionManager.sharedInstance.sessions.count
}
```

```swift
func tableView(
    tableView: UITableView,
    cellForRowAtIndexPath indexPath: NSIndexPath)
    -> UITableViewCell {
    let cell = studySessionTable
    .dequeueReusableCellWithIdentifier("studySessionCell")!
    let dateDiff = NSDate()
    .timeIntervalSince1970 - StudySessionManager
    .sharedInstance.sessions[indexPath.row].createdAt
    var formattedTime = NSDateComponentsFormatter().stringFromTimeInterval
    if formattedTime.rangeOfString(":") == nil {
    formattedTime = "\(formattedTime) seconds ago"
    } else {
    formattedTime = "\(formattedTime) ago"
    }
    cell.textLabel?.text = formattedTime
    return cell
}
```

