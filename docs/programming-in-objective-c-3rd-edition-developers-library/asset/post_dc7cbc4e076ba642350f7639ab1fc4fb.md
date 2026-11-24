
The click1 method is defined to return a value of type IBAction. (This is defined as void in the UI nibDeclarations.h header file.) Like IBOutlet, Xcode uses this identifier when it examines your header file to identify methods that can be used as actions.

Now it's time to modify the corresponding iPhone_AppDelegate.m implementation file for your class. Here you synthesize the accessor methods for your display property (the window access methods are already synthesized for you) and add the definition for your click1 method.

### Note

Before you make any changes, take a look at the @synthesize directive that Xcode has inserted:

```
@synthesize window=_window;
```

As mentioned in an earlier note, this associates the instance variable _window with the property window, as defined in the interface section. The reason this is done is to encourage access through the synthesized accessor methods as opposed to direct access through the instance variable.

Now edit your implementation file so that it resembles the one shown in Program 21.1.

## Program 21.1 iPhone_AppDelegate.m

```
#import "iPhone_AppDelegate.h"

@implementation iPhone_AppDelegate

@synthesize window=_window, display;

- (BOOL)application:(UIApplication *)application
didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // Override point for customization after application launch.
    //self.window makeKeyAndVisible;
    return YES;
}

-(IBAction) click1
{
    display.text = @"1";
}

- (void) dealloc {
    [window release];
    [display release];
    [super dealloc];
}

@end
```

The applicationDidFinishLaunchingWithOptions: method is automatically called by the iPhone runtime system once, as its name implies, your application has finished launching. This is the place where you can initialize your instance variables, draw things on the screen, and make your window visible to display its contents. This last action is done by sending the makeKeyAndVisible message to your window at the end of the method.

The click1 method sets the outlet variable display to the string 1 by setting UILabel's text property. After you connect the pressing of the button to the invocation of this method, it can perform the desired action of putting a 1 into the display in the iPhone's window. To make the connection, you must now learn how to use the interface design tool built into Xcode.

## Designing the Interface

In Figure 21.4, and in your Xcode main window, notice a file called MainWindow.xib. An xib file contains information about the user interface for your program, including information about its windows, buttons, labels, tab bars, text fields, and so on. Of course you don't have a user interface yet! That's the next step.

Select the MainWindow.xib file from the left pane. This causes the interface design tool to appear, as shown in Figure 21.8. The right panel shows the iPhone's main window, which starts out empty and with a white background by default.

![](img/5fde706c2403471710635b881cbb8ab4_476_0.png)

### Figure 21.8 User Interface design pane.

From the View menu, select Utilities, Attributes Inspector and next select Utilities, Object Library. Your window should appear as depicted in Figure 21.9 in one of its display formats. (Look at the various options selected in the Editor and Tool bars if you want to try to match your screen to the figure. This figure shows the Attributes Inspector in the top rightmost pane and the Object Library in the bottom rightmost pane in icon view mode.)

The first thing we'll do is set the iPhone's window to black. To do this, first click inside the iPhone's window in the middle pane.

If you glance down to the View section of the Inspector pane, you'll see an attribute labeled Background. If you click inside the white-filled rectangle next to Background, it brings up a choice of colors for you. Choose Black Color, which changes the rectangle next to the Background attribute in the Inspector from white to black.

![](img/5fde706c2403471710635b881cbb8ab4_477_0.png)

### Figure 21.9 Interface Builder MainWindow.xib.

If you take a look at the middle pane, which represents the iPhone’s window, you see that it has changed to black, as shown in Figure 21.10.

![](img/5fde706c2403471710635b881cbb8ab4_477_1.png)

### Figure 21.10 iPhone’s window changes to black.

You can create new objects in your iPhone interface window by dragging an object from the Object Library pane into the iPhone window. Drag a Label now. Release the mouse when the label is near the left of the window, close to the top, as shown in Figure 21.11.

![](img/5fde706c2403471710635b881cbb8ab4_478_0.png)

Blue guide lines appear as you move the label around inside your window. Sometimes they will appear to help you align objects with other objects previously placed in the window. At other times, they appear to make sure your objects are spaced far enough apart from other objects and from the edges of the window, to be consistent with Apple's interface guidelines.

You can always reposition the label in the window at any time in the future by selecting it and dragging it to another spot inside the window.

Let's now set some attributes for this label. In your iPhone window, if it's not currently selected, click the label you just created to select it. Notice that the Inspector pane gives you information about the currently selected object in your window. We don't want any text to appear by default for this label, so change the Text Value to an empty string. (That is, delete the string Label1 from the text field shown in the Inspector's pane.)

For the Alignment attribute, select the right-justified icon. Finally, change the background color for the label to blue (or any other color you choose), like you changed the window's background color to black.

Now let's change the size of the label. Go back to Window and simply resize the label by pulling out along its corners and sides. Resize and reposition the label so that it looks like the one shown in Figure 21.12.

![](img/5fde706c2403471710635b881cbb8ab4_479_0.png)

### Figure 21.12 Changing the label's attributes and size.

Now we'll add a button to the interface. From the Object Library pane, drag a Rounded Rect Button object into your interface window, placing it toward the lower-left corner of the window, as shown in Figure 21.12 (note this figure shows the Object Library window changed from icon to list view). You can change the label on the button in one of two ways: by double-clicking on the button and then typing your text, or by setting the Title field in the Inspector pane. Either way you choose, make your window match the one shown in Figure 21.13.

Now we have a label that we want to connect to our display instance variable in our program so that when we set the variable in our program the label's text will be changed.

We also have a button labeled 1 that we want to set to invoke our click1 method whenever it gets pressed. That method sets the value of display's text field to 1. And because that variable will be connected to the label, the label will then be updated. As a recap, here's the sequence we want to set up:

- 1. The user presses the button labeled 1.
- 2. This event causes the click1 method to be executed.
- 3. The click1 method changes the text property of the instance variable display to the string 1.
- 4. Because the `UILabel` object `display` connects to the label in the iPhone's window, this label updates to the corresponding text value, or to the value 1.

![](img/5fde706c2403471710635b881cbb8ab4_480_0.png)

### Figure 21.13 Adding a button to the interface.

For this sequence to work, we just need to make the two connections. There are several ways to do this, here we'll just describe one method.

First, let's get the source code displayed in the third pane. To do this, first select View, Utilities, Hide Utilities. Next select View, Editor, Assistant. Hopefully, your Xcode window will be close to that shown in Figure 21.14.

First, let's connect the button to the `fraction` method `click1`. You do this by holding down the Control key while you click on the button and drag the blue line that appears on the screen to the click1 method displayed in the rightmost pane (and you can drag it to either the method where it's declared in the interface section or where it's defined in the implementation section). This is shown in Figure 21.15.

Now, let's connect the `display` variable to the label. Select the label in the iPhone's window, hold down the Control key and click-drag the blue line that appears to the `display` property declaration in the interface file. This is shown in Figure 21.16.

When you release the mouse, the connection is made.
