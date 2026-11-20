

## 编写代码

到此为止，我们已将大量 UI 元素连接到代码中，并准备好编写将更改 UI 组件的代码。您可以退出分屏视图（助理编辑器），切换到标准编辑器，在那里一次只能看到一个视图，然后单击 ViewController.swift 以便开始编辑代码。

首先：让我们创建一些全局变量，以便控制计时器、剩余时间和其他小事。将以下代码添加到您的 ViewController 中：

```
var timer:NSTimer!
var paused = false
var timeLeft = 0
var defaultTimeLeft = 180
```

在这里，我们只是通过创建一个可用于实际倒计时的计时器来设置一些全局变量。我们还想知道计时器是否暂停。显然，我们必须知道还剩多少时间，因为 NSTimer 不会倒计时，只会正向计时。我们要确保使用约定好的剩余时间进行倒计时。此时间以秒为单位，起始值为 180 秒，即 3 分钟。不过，为了调试代码，我会将此数字改为 5 或 3，这样您每次测试时都不必等待 3 分钟让计时器结束；然后，当您准备好投入生产时，可以将其设置为 180 秒（3 分钟），甚至将其设为可自定义。

下一步是更新我们的 viewDidLoad 方法，该方法在加载此视图时会被调用。让我们向 viewDidLoad 添加一些代码来初始化变量：

单击此处查看代码图片

```
override func viewDidLoad() {
    super.viewDidLoad()
    studySessionTable.delegate = self
    studySessionTable.dataSource = self
    changeStartButton()
    timeLeft = defaultTimeLeft
}
```

这里我们稍微超前了一点。为了控制该表格、对其进行更改并获取更改通知，我们需要将我们的类变成一个特殊的表格类。具体来说，我们需要让我们的类采纳两个协议：UITableViewDelegate 和 UITableViewDataSource。这两个协议具有不同的含义和功能。UITableViewDelegate 用于控制表格以及诸如行数和分区数等事项。UITableViewDataSource 用于控制表格内部的数据。我们需要能够正确填充该表格，这就是为什么我们需要这两个协议。要采纳这些协议，我们需要更新类签名：

```
class ViewController: UIViewController, UITableViewDelegate,
UITableViewDataSource {
```

现在 viewDidLoad 中的这两行代码会更有意义了。我们想知道当表格上发生更改时应通知哪个类，答案就是这个类：

```
studySessionTable.delegate = self
studySessionTable.dataSource = self
```

在我们的初始化器中，我们还将默认剩余时间设置为我们决定的值。

下一步是填补我们称之为 changeStartButton() 的缺失方法。将此方法添加到您的 ViewController 类中：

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

此方法代码量较大，但其功能很简单。如果计时器已暂停，我们将按钮文本设置为“暂停”，将按钮设置为红色，将按钮设置为圆形，并将边框也设置为红色。如果未暂停，我们也做同样的事情，只不过按钮文本为“开始”，按钮及其边框为绿色。我们正在复制 iPhone 计时器按钮的外观及其完美的圆形形状。当暂停和未暂停时，它也会在红色和绿色之间切换。添加 clipsToBounds 有助于制作外观美观的按钮，并使此视图的内容保持在其自身边界内。尝试这些数字和设置，以获得您想要的效果。

下一步是在点击开始/暂停按钮时更新它。我们已经有一个在点击时会被调用的方法，所以让我们来看看该方法并编写启动计时器所需的代码。我们的代码中可能仍然存在关于未采纳数据源协议的错误，我们将在几行代码后修复它。请按以下方式更新您的 timerStartStopTapped 方法：

```
@IBAction func startStopTapped(sender: AnyObject) {
    if paused {
    timer = NSTimer
    .scheduledTimerWithTimeInterval(
    1,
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

在这里，当用户点击开始/停止按钮时，我们检查学习会话是否已暂停。如果当前已暂停，我们将通过创建一个每秒触发一次的新计时器来取消暂停。当计时器触发时，它将调用 timerTick 方法。显然，我们尚未编写 timerTick 方法，但马上就会。如果计时器未暂停，我们想暂停计时器，这可以通过调用 timer.invalidate() 来完成。在某种意义上，我们并不是暂停计时器，而是完全销毁计时器并每次从头重新创建。引用 invalidate 的文档：

> 停止接收器再次触发，并请求将其从运行循环中移除。

很明显，我们必须创建一个新计时器来取消暂停。此方法完成后，我们会调用 changeStartButton 方法，根据会话是否暂停来更新开始按钮的外观。该方法还负责切换 paused 变量的值。

我们尚未编写计时器触发时调用的方法，因此接下来应该编写该方法。让我们将以下代码添加到我们的 ViewController 类中。timerTick 方法将执行两件事：正确格式化时间以在 timerLabel 上显示，以及如果计时器没有剩余时间，则再次使计时器失效并向学习会话列表添加一条新记录。我们将使用一个特殊的自定义学习会话类，该类尚未创建，我们将在该方法之后创建它。

```
func timerTick(timer:NSTimer) {
 if timeLeft > 0 {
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
 ,
 atIndex: 0)
 studySessionTable.reloadData()
```

天哪，代码墙真高，Batman！代码很多，但让我们来拆解一下。我们大部分代码都在格式化时间和保存会话。让我们来回顾一下。首先，我们必须检查还剩多少时间。在检查时间是否小于 0 的同时，我们也可以递减剩余时间。在检查之前递减很重要。我们不希望计时器上出现 -1。

接下来的四行代码用于为计时器格式化时间。我们使用这些变量将剩余秒数格式化为分钟和秒，必要时添加适当的前导 0。我们为此任务使用了一些三元运算符。我们需要用新的格式良好的计时器文本更新计时器，因此接下来我们这样做。

如果计时器已低于 0 且时间已到，我们需要将 timeLeft 变量重置回默认剩余时间（3 分钟或 5 秒，或您设置的任何默认时间）。仅设置变量目前还不会改变任何可视内容。我们将计时器标签设置为 "00:00"，使其看起来没有剩余时间。我们使用 timer.invalidate() 终止计时器。我们再次更改开始按钮的外观。我们使用特殊的 Study Session Manager 插入一个新的学习会话。最后，我们重新加载表格数据，因为我们刚刚为表格创建了一条新记录，并希望它显示出来。

因为我们还没有学习会话类，所以接下来应该创建它。我们将在此使用单例模式来保持 Study Session Manager 的单个实例。创建一个新文件 StudySessionManager.swift，并向其中添加以下代码：

```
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

在这里，我们为学习会话创建一个基本模型。我们创建一种带有 createdAt 和 finishedAt 变量的学习会话对象，以防需要两者。我们通过使用 static let sharedInstance 等于 StudySessionManager 的新实例，将 Study Session Manager 设为单例。静态变量的作用方式与类函数相同，它们属于类而不属于类的实例。目前还没有类成员变量，但可以使用 static，其作用方式类似。static 和 class 之间的主要区别在于 class 可以在子类中被重写，而 static 不能。

将此类和结构体添加到我们的代码中，消除了由于缺少 StudySessionManager 而在 ViewController 中出现的错误，这很好，但仍未消除与 UITableViewDataSource 协议相关的错误。让我们现在来解决这个问题。

