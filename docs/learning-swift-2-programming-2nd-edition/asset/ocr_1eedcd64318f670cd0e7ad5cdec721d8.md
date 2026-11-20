# # Writing the Code

At this point we have hooked up a serious number of UI elements to our code, and we are ready to write code that will change the UI components. You can switch out of the split-screen view (the assistant editor) and move over to the standard editor, where we can see one view at a time, and then click on the ViewController.swift so that we can start editing our code.

First things first: Let's make some global variables so that we can control our timer and time left and other little things. Add the following code to your ViewController:

```
```
var timer:NSTimer!
var paused = false
var timeLeft = 0
var defaultTimeLeft = 180
```
```

Here we are just setting some global variables by creating a timer that we can use to do the actual countdown with. We also want to know whether the timer is paused. We obviously have to know how much time is left, since the NSTimer does not count down but only counts. We want to make sure that we are counting down using the amount of time we agreed would be left. This time is in seconds, and we start this off with 180 seconds, which is 3 minutes. For debugging code, however, I would change this number to 5 or 3 so that you don't have to wait 3 minutes for the timer to be done every time you test this; then, when you are ready for production, you can set this to 180 for 3 minutes, or even make it customizable.

The next step is to update our viewDidLoad method, which gets called when this view is loaded. Let's add some code to our viewDidLoad to initialize the variables:

Click here to view code image

```
```
override func viewDidLoad() {
    super.viewDidLoad()
    studySessionTable.delegate = self
    studySessionTable.dataSource = self
    changeStartButton()
    timeLeft = defaultTimeLeft
}
```
```

We are jumping ahead of ourselves a little bit here. To control that table and make changes on it and get informed of changes that happen, we need to make our class a special table class. Specifically, we need to make our class adopt two protocols, UITableViewDelegate and UITableViewDataSource. These two protocols have different meanings and functionality. The UITableViewDelegate is for controlling a table and controlling such things as number of rows and sections. The UITableViewDataSource is for controlling the data inside of that table. We need to be able to properly populate that table, and that's why we need both protocols. To adopt these protocols, we need to update the class signature:

Click here to view code image

```
```
class ViewController: UIViewController, UITableViewDelegate,
UITableViewDataSource {
```
```

Now the two lines of code in our viewDidLoad will make more sense. We want to