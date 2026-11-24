![](bbox=[0.123, 0.081, 0.796, 0.392])

If you don't like the look of any of these, keep in mind that you can entirely redesign them with a ControlTemplate that I'll explore in a future chapter.

Like all FrameworkElement derivatives, the default values of the HorizontalAlignment and VerticalAlignment properties are Stretch. However, by the time the button is loaded, the HorizontalAlignment property has been set to Left, the VerticalAlignment is Center, and a nonzero Padding has also been set. Although the Margin property is zero, the visuals contain a little built-in margin that surrounds the Border.

ButtonBase defines the Click event, which is fired when a finger, mouse, or stylus presses the control and then releases, but that behavior can be altered with the ClickMode property. Alternatively, a program can be notified that the button has been clicked through a command interface that I'll discuss in Chapter 6.

The classic button is Button. There's nothing really special about HyperlinkButton except that it looks different as a result of a different template. RepeatButton generates a series of Click events if held down for a moment; this is mostly intended for the repeat behavior of the ScrollBar.

Each click of the ToggleButton toggles it on and off. The screen shot shows the on state. CheckBox defines nothing public on its own; it simply inherits all the functionality of ToggleButton and achieves a different look with a template.

ToggleButton defines an IsChecked property to indicate the current state, as well as Checked and Unchecked events to signal when changing to the on or off state. In general, you'll want to install handlers for both these events, but you can share one handler for the job.

The IsChecked property of ToggleButton is not a bool. It is a Nullable<bool>, which means that it can have a value of null. This oddity is to accommodate toggle buttons that have a third "indeterminate" state. The classic example is a CheckBox labeled "Bold" in a word-processing program: If the selected