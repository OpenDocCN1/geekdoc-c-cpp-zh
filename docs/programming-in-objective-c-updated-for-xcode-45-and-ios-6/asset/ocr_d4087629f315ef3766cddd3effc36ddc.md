![](bbox=[0.313, 0.182, 0.683, 0.463])

Figure 21.5 iPhone_1 project with SDK and Configuration options set.

ods to respond to actions that occur in the iPhone's window, such as the pressing of a button or the movement of a slider. As you'll see, it's in the Interface Builder application that you make the actual connection between these controls and the corresponding methods.

The class will also have instance variables whose values correspond to some control in your iPhone's window, such as the name on a label or the text displayed in an editable text box. These variables are known as outlets, and like your action routines, in Interface Builder you connect your instance variables to the actual control in the iPhone's window.

For our first application, we need a method that responds to the action of the pressing of the button labeled 1. We also need an outlet variable that contains (among other information) the text to be displayed in the label that we create at the top of the iPhone's window.

Edit the file iPhone_1AppDelegate.h to add a new UILabel variable called display and declare an action method called clickIt: to respond to the pressing of the button. Your interface file should look as shown in Program 21.1. (The comment lines automatically inserted at the head of the file are not shown here.)

# Program 21.1 iPhone_1AppDelegate.h

```
#import <UIKit/UIKit.h>

@interface iPhone_1AppDelegate : NSObject <UIApplicationDelegate> {
UIWindow *window;
IBOutlet ...
```