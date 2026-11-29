Even then, you might be rejected for creating items that could potentially “confuse” the end user.

# ## Creating Controls

The process of building a `UIControl` generally involves four distinct steps. As Recipe 2-5 demonstrates, you begin by subclassing `UIControl` to create a new custom class. In that class, you lay out the visual look of the control in your initialization. Next, you build methods to track and interpret touches, and you finish by generating events and visual feedback.

Nearly all controls offer value of some kind. For example, switches have `isOn`, sliders have a floating-point `value`, and text fields offer `text`. The kinds of values you provide with a custom control are arbitrary. They can be integers, floats, strings, or even (as in Recipe 2-5) colors.

In Recipe 2-5, the control layout is basically a colored rectangle. More complex controls require more complex layout, but even a simple layout like the one shown here can provide all the touch interaction space and feedback needed for a coherent end-user experience.

# ## Tracking Touches

`UIControl` instances use an embedded method set to work with touches. These methods allow the control to track touches throughout their interaction with the control object:

+   - `beginTrackingWithTouch:withEvent:`—Called when a touch enters a control’s bounds.
+   - `continueTrackingWithTouch:withEvent:`—Follows the touch with repeated calls as the touch remains within the control bounds.
+   - `endTrackingWithTouch:withEvent:`—Handles the last touch for the event.
+   - `cancelTrackingWithEvent:`—Manages a touch cancellation.

Add your custom control logic by implementing any or all these methods in a `UIControl` subclass. Recipe 2-5 uses the begin and continue methods to locate the user touch and track it until the touch is lifted or otherwise leaves the control.

# ## Dispatching Events

Controls use target-action pairs to communicate changes triggered by events. When you build a new control, you must decide what kind of events your object will generate and add code to trigger those events.

Add dispatching to your custom control by calling `sendActionsForControlEvents:`. This method lets you send an event (for example, `UIControlEventValueChanged`) to your control’s targets. Controls transmit these updates by messaging the `UIApplication` singleton. As Apple notes, the application acts as the centralized dispatch point for all messages.