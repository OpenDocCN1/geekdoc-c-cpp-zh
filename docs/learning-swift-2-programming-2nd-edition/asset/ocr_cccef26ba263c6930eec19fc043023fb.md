# Hooking Up the UI to Code

Now we need to be able to control these UI elements in our code so that we can do things like change the label from `0:00` to `2:34`. To do this, we want to have the Storyboard and the code open at the same time. It helps to first hide the document outline (Editor, Hide Document Outline). It also helps to hide the utilities (Command-Option-0). We want to show the assistant editor by clicking the Assistant Editor button (see Figure 12.8) or pressing Command-Shift-Return.

![](bbox=[0.22, 0.2, 0.78, 0.26])

Figure 12.8 The Assistant Editor button

You should now have the code and the Storyboard open at the same time. We need a few things to happen here. We need a reference to the timer label, we need something to happen when we click the Start/Pause button, and we need a reference to the table view so we can populate it. First, the label.

Click and drag from the label into the class right above `override func viewDidLoad()`. Choose the Connection as Outlet and the Name as TimerLabel. This will make a variable we can reference when setting things on the timer label.

Click here to view code image

```
@IBOutlet var timerLabel: UILabel!
```

Now we need a reference to the Start/Stop button and a method to run when the button is clicked.

Click and drag over to the code (while holding down Control) from the Start/Stop button, and do the same thing. Choose the Connection as Outlet and the Name as timerStartPauseButton, and click Connect. This will add the following code to your ViewController class:

Click here to view code image

```
@IBOutlet var timerStartPauseButton: UIButton!
```

Now we also need to be notified when someone clicks that button, and run a method.

Click and drag from the button again (while holding down Control) over to the bottom area of the code (below the didReceiveMemoryWarning method). Choose the Connection as Action and the Name as timerStartStopTapped, and click Connect. This will add a method that gets called every time that button is tapped. This nets you the following method:

Click here to view code image

```
@IBAction func timerStartStopTapped(sender: AnyObject) { }
```

At this point we need only one more reference and that is to our table. Click and drag the table (while holding down Control) over to the top area of the code, and choose the Connection as Outlet and the Name as studySessionTable. Click Connect and we are good as gold. Now it's time to write the code to make this app work.