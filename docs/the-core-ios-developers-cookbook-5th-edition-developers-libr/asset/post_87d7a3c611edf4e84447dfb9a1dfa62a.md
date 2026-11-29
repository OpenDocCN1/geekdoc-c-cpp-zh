
- NSFontAttributeName—Provides a UIFont instance.
- NSForegroundColorAttributeName—Provides a UIColor instance.
- NSShadowAttributeName—Provides an NSShadow instance that can specify shadow offset, blur radius, and shadow color.
- NSUnderlineStyleAttributeName—Provides an NSNumber instance that wraps the number of required underlines.

For example, Recipe 2-4 sets a segmented control's text color to white for its selected state. Whenever the control is selected twice in a row, the text color changes from white to red.

## Recipe 2.4 Creating a Segmented Control Subclass That Responds to a Second Tap

```
@class SecondTapSegmentedControl;

@protocol SecondTapSegmentedControlDelegate <NSObject>
- (void) performSegmentAction: (SecondTapSegmentedControl *) aDTSC;
@end

@interface SecondTapSegmentedControl : UISegmentedControl
@property (nonatomic, weak)
    id <SecondTapSegmentedControlDelegate> tapDelegate;
@end

@implementation SecondTapSegmentedControl

- (void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event
{
    [super touchesEnded:touches withEvent:event];

    if (self.tapDelegate)
        [self.tapDelegate performSegmentAction:self];
}
@end
```

> Get This Recipe's Code
> 
> To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 2.

## Working with Switches and Steppers

The `UISwitch` object offers a simple on/off toggle that lets users choose a Boolean value. The switch object contains a single (settable) value property, called `on`. This property returns either YES or NO, depending on the current state of the control. You can programmatically update a switch's value by changing the property value directly or calling setOn:animated:, which offers a way to animate the change:

```
- (void)didSwitch:(UISwitch *)theSwitch
{
    self.title = [NSString stringWithFormat:@"%@%@",
                  theSwitch.on ? @"On" : @"Off"];
}
```

```
- (void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];
    // Create the switch
    UISwitch *theSwitch = [[UISwitch alloc] init];
    // Trigger on value changes
    [theSwitch addTarget:self action:@selector(didSwitch:)
        forControlEvents:UIControlEventValueChanged];
    [self.view addSubview:theSwitch];
    // Initialize to "off"
    theSwitch.on = NO;
    self.title = @"Off";
}
```

In this example, when the switch updates, it changes the view controller's title. IB offers relatively few options for working with a switch. You can enable it and set its initial value, but beyond that there's not much to customize. A switch produces a value-changed event when a user adjusts it.

### Note

Do not name UISwitch instances as switch. Recall that switch is a reserved C word; it is used for conditional statements. This simple oversight has tripped up many iOS developers.

The UIStepper class provides an alternative to sliders and switches. Whereas a slider offers a continuous range of values, a switch offers a simple Boolean on/off choice; steppers fall somewhat in the middle. Instances present a pair of buttons, one labeled – and the other labeled +. These iteratively increment or decrement the value property.

You generally want to assign a range to the control by setting its minimumValue and maximumValue to some reasonable bounds so the control ties in more tightly to actual application features such as volume, speed, and other measurable amounts. You do not have to do so, but there are few use cases in which you want to allow user input for unbounded variables. You can make the stepper “wrap” by setting its wraps property to YES. When the value exceeds the maximum or falls below the minimum, the value wraps around from min to max or max to min, depending on the button pressed.

By default, the stepper autorepeats. That is, it continues to change as long as the user holds one of its buttons. You can disable this by setting the autorepeat property to NO. The amount the value changes at each tap is controlled by the stepValue property. Don’t ever set stepValue to 0 or a negative number, or you’ll raise a runtime exception.

You can configure the interfaces of both switches and steppers with tint color properties and custom artwork. For switches, this includes the onTintColor, tintColor, and thumbTintColor properties for custom coloring and onImage and offImage properties for custom artwork. UIStepper includes tintColor as well as divider, increment, and decrement images that you can configure by state.

## Recipe: Subclassing UIControl

UIKit provides many prebuilt controls that you can use directly in your applications. There are buttons and switches and sliders and more. But why stop there? You don’t have to limit yourself to Apple-supplied items. Why not create your own?

Recipe 2-5 demonstrates how to subclass UIControl to build new controls from scratch. This example creates a simple color picker. It lets the user select a color by touching or dragging within the control. As the user traces left and right, the color changes hue. Up and down movements adjust the color’s saturation. The brightness and alpha levels for the color are fixed at 100%.

This is a really simple control to work with because there’s not much interaction involved beyond retrieving the x and y coordinates of the touch. It provides a basic example that demonstrates most of the development issues involved in subclassing UIControl.

So why build custom controls? First, you can set your own design style. Elements that you place into your interface can and should match your application’s aesthetics. If Apple’s prebuilt switches, sliders, and other GUI elements don’t provide a natural fit into your interface, custom-built controls satisfy your application’s needs without sacrificing cohesive design.

Second, you can create controls that Apple didn’t provide. From selecting ratings by swiping through a series of stars, or choosing a color from a set of pop-up crayons, custom controls allow your app to interact with the user beyond the system-supplied buttons and switches in the SDK. It’s easy to build unique eye-catching interactive elements by subclassing UIControl.

Finally, custom controls allow you to add features that you cannot access directly or through subclassing. With relatively little work, you can build your own buttons and steppers from the ground up, which means you can adjust their interaction vocabulary exactly as you wish.

Always keep your custom items visually distinct from system supplied ones. Don’t run afoul of HIG issues. When you do use lookalike items, you may want to add a note to Apple when submitting apps to the App Store. Make it clear that you have created a new class rather than using private APIs or otherwise accessing Apple’s objects in a manner that’s not App Store safe. Even then, you might be rejected for creating items that could potentially “confuse” the end user.

### Creating Controls

The process of building a `UIControl` generally involves four distinct steps. As Recipe 2-5 demonstrates, you begin by subclassing `UIControl` to create a new custom class. In that class, you lay out the visual look of the control in your initialization. Next, you build methods to track and interpret touches, and you finish by generating events and visual feedback.

Nearly all controls offer value of some kind. For example, switches have `isOn`, sliders have a floating-point `value`, and text fields offer `text`. The kinds of values you provide with a custom control are arbitrary. They can be integers, floats, strings, or even (as in Recipe 2-5) colors.

In Recipe 2-5, the control layout is basically a colored rectangle. More complex controls require more complex layout, but even a simple layout like the one shown here can provide all the touch interaction space and feedback needed for a coherent end-user experience.

### Tracking Touches

`UIControl` instances use an embedded method set to work with touches. These methods allow the control to track touches throughout their interaction with the control object:

- `beginTrackingWithTouch:withEvent:`—Called when a touch enters a control’s bounds.
- `continueTrackingWithTouch:withEvent:`—Follows the touch with repeated calls as the touch remains within the control bounds.
- `endTrackingWithTouch:withEvent:`—Handles the last touch for the event.
- `cancelTrackingWithEvent:`—Manages a touch cancellation.

Add your custom control logic by implementing any or all these methods in a `UIControl` subclass. Recipe 2-5 uses the begin and continue methods to locate the user touch and track it until the touch is lifted or otherwise leaves the control.

### Dispatching Events

Controls use target-action pairs to communicate changes triggered by events. When you build a new control, you must decide what kind of events your object will generate and add code to trigger those events.

Add dispatching to your custom control by calling `sendActionsForControlEvents:`. This method lets you send an event (for example, `UIControlEventValueChanged`) to your control’s targets. Controls transmit these updates by messaging the `UIApplication` singleton. As Apple notes, the application acts as the centralized dispatch point for all messages.
