First, create a new button to go on the screen. To do this you simply create a new instance of a button by calling the static method FromType on the UIButton class. Use the button type of RoundedRect from the UIButtonType enumeration so that it matches the button you used on the previous example.

Because the button is created programmatically, its position within the UIWindow must also be set programmatically. To do this you need to set the Frame of the button. You can create a new System.Drawing.RectangleF and pass that to the button's Frame property. To make the examples match a little more, you also want to use the SetTitle method to set the initial text of the button to My Button.

If you decided to run the code straight away, you wouldn't actually see the button displayed at all. This is because you need to add it to the window. You can do this simply by calling the AddSubview on your window and passing in the button you just created. The code to programmatically add a button should look like Listing 2-3 and should be in the FinishedLaunching method.

```
LISTING 2-3: Adding a button programmatically

var button = UIButton.FromType(UIButtonType.RoundedRect);
var frame = new System.Drawing.RectangleF(35f, 30f, 250f, 40f);
button.Frame = frame;
button.SetTitle("My Button", UIControlState.Normal);
window.AddSubview(button);
```

When you run the app now, the button appears, but when someone clicks the button, nothing happens. This is where you now to handle the TouchUpInside event. Luckily you don't have to dive into any actions to get this to work; you can simply handle the event as you would in .NET. The button instance exposes all the events available to the button that you saw earlier while using Interface Builder. When you add the event for TouchUpInside, your code should look similar to Listing 2-4. Obviously this depends on how you have implemented the event, but you should get the same results whichever way you do. This example uses a lambda to create the anonymous delegate.

```
LISTING 2-4: Adding a touch event to a button programmatically

var button = UIButton.FromType(UIButtonType.RoundedRect);
var frame = new System.Drawing.RectangleF(35f, 30f, 250f, 40f);
button.Frame = frame;
button.SetTitle("My Button", UIControlState.Normal);
button.TouchUpInside += (sender, e) => {
    button.SetTitle("Clicked", UIControlState.Normal);
};
window.AddSubview(button);
```

Notice how little code you need to write using Interface Builder comparatively. However, you can see it's much more explicit using code to create the new objects than it is letting .xib files do this for you.