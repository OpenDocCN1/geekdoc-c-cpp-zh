
"Paused" (see Figure 12.3). When the study session is paused or hasn't started yet, the button turns green and reads "Start" (see Figure 12.4). This app combines a nice little collection of different app components to make a simple app, with knowledge you can carry to other app-building ventures. Let's make it happen.

![](img/52b52307303d327153a75a69627fcdfc_206_0.png)

Figure 12.3 Study session going

![](img/52b52307303d327153a75a69627fcdfc_207_0.png)

Figure 12.4 Study session not going

## Creating the User Interface

The first step is to head into our Storyboard and build our user interface. You first need to add the timer label to the screen. You can find the label in the Object library, which has a text box at the bottom where you can type "Label." After you find the label in the object library (see Figure 12.5), you can drag it onto the Storyboard. Try to drag it toward the top of the view.

![](img/52b52307303d327153a75a69627fcdfc_208_0.png)

Figure 12.5 The label in the object library

At this point, with the label selected, you want to open up the attributes inspector (see Figure 12.6). It is part of the third column on the right, the utilities column. If you don't have it open, you can either click the fourth icon in the utilities or press Command-Option-4.

![](img/52b52307303d327153a75a69627fcdfc_208_1.png)

Figure 12.6 The attributes inspector

Here you can change the font to Custom, and then you can change the font to Helvetica Neue, the style to UltraLight, and the size to 109. Drag the label to be the full width of the view, and it should snap into place. Double-click the label and write in the text 0:00.

Now find a button in the Object Library (the same place you found the label), and drag that onto the middle of the screen. You should get some crosshairs confirming that you are in fact dropping it in the middle. Don't worry, we'll add styles and constraints in just a minute to make sure it stays there. Double-click the button and label it Start. Also resize the button to be the same width and height. I resized it to 100 height and 100 width.

Now find Table View in the Object library, but be careful not to accidentally grab Table View Controller because we are specifically looking for a table view. Drag that table view onto the bottom of the screen. It should lock into the bottom of the screen and make it about the bottom 15% in height; just eye it when you drag its size around, but do make it exactly the full width of the screen.

Find a table view cell in the Object library, and drag it into the table you just created. Now be careful when selecting things on the view because you might be selecting the table itself or the cell within the table. Be sure to make that distinction by checking what you selected in the attributes inspector; it should indicate the thing you selected at the top. Make sure you have the table view selected and the attributes inspector selected; then set the Table View Content to be Dynamic Prototypes and set the Style to be Grouped.

Now select the single row itself within the table view. Your attributes inspector should read, at the top, "Table View Cell." Change the Style to be Custom. Set the Identifier to be studySessionCell. Selection is nice when it's set to Blue. If you scroll down a little in the attributes inspector, I also like to set the Background to be White Color.

You should be good to go as far as setting up your initial view. We need to add some constraints so that your view stays in place nicely when we have different devices.

## Adding Constraints

By adding constraints, we will make sure that our devices can all view a neatly formatted version of our app even if the screens are different sizes. We have to specify at least the X and Y of a constraint for it to be legit, but I like to add a width and a height too to be complete. When you add constraints, they will start out red in color, which means that you haven't added enough constraints or information for Xcode to figure out how you want your objects laid out.

To add a constraint, you simply click and drag from the item you want to add a constraint to while holding down Control on the keyboard. The direction in which you drag and how far you drag will determine what type of constraint gets added. We want to first add a width and a height constraint. We are constraining this component to itself, so this will be a constraint added directly to the label from the label. Click and drag from the label to the left while pressing Control on the keyboard, and don't drag outside the label but stay within its bounds. When you let go of the mouse, you should see a drop-down appear for adding a constraint for width. Click that constraint and now we can add a height constraint. Click and drag while holding Control, and this time drag upward. You should see a constraint option pop up for a height. Click that constraint and you are good to go for the width and height of the label. We should now add constraints for the X and Y position of the label. We want it to be horizontally centered in the view and positioned based on the top layout guide.

By the way, your label should still have red constraint marks around it because we have not fulfilled the constraint yet for at least the X and Y. To add the top layout guide constraint, drag (while holding down Control) up and out of the label. When you get to the top, the view should highlight (turn blue, instead of just the label). Let go and you should have two options, one to center vertically and the other labeled Vertical Spacing to Top Layout Guide—that's the one you want.

You now have three constraints for this timer label. To add the center-horizontally constraint, just click and drag outside and to the left and down (normally to the left only, but because there isn't any room over there, we drag to the left and down), while holding Control, and you should get a choice of constraint for Center Horizontally in Container. After you have those four constraints, our label is constrained and good to go. The constraint lines should now all be blue with no red lines visible, so we know that Xcode agrees that we are good to go, too.

The next step is to add constraints to the button. We just want to center it horizontally and vertically in the container. So just click and drag while holding down Control to the left outside of the button, and choose Center Vertically in Container. Click and drag while pressing Control downward outside of the button, and select Center Horizontally in Container.

We also want to add constraints to our table. Since we can't easily add a bottom constraint for our table, the easiest way to achieve this is to use the document outline. If the document outline isn't showing, you can go to Editor, Show Document Outline, which will make the document outline appear. When you have the document outline visible, you can click and drag while holding down Option, in the same way you did from the Storyboard, so click and drag from the table view to the view and select Vertical Spacing to Bottom Layout Guide (see Figure 12.7). Now that you are a pro at adding constraints, also add width and height, and center horizontally for the table.

![](img/52b52307303d327153a75a69627fcdfc_210_0.png)

Figure 12.7 Adding constraints in the document outline

After you have all those constraints for the table, we are all set with constraints. The next step is to hook up the UI elements to our code.

## Hooking Up the UI to Code

Now we need to be able to control these UI elements in our code so that we can do things like change the label from `0:00` to `2:34`. To do this, we want to have the Storyboard and the code open at the same time. It helps to first hide the document outline (Editor, Hide Document Outline). It also helps to hide the utilities (Command-Option-0). We want to show the assistant editor by clicking the Assistant Editor button (see Figure 12.8) or pressing Command-Shift-Return.

![](img/52b52307303d327153a75a69627fcdfc_211_0.png)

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
