```
- (void)willAnimateRotationToInterfaceOrientation:
(UIInterfaceOrientation)toInterfaceOrientation
duration:(NSTimeInterval)duration
{
    [super willAnimateRotationToInterfaceOrientation:
    toInterfaceOrientation duration:duration];
    [self updateViewControllerConstraints];
}
```

# Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 5.

# Debugging Your Constraints

The most common problems you encounter when adding constraints programmatically are ambiguous and unsatisfiable layouts. Expect to spend a lot of time at the Xcode debugging console and don't be surprised when you see a large dump of information that starts with the phrase "Unable to simultaneously satisfy constraints."

iOS does its best at runtime to let you know which constraints could not be satisfied and which constraints it has to break in order to proceed. Often, it suggests a list of constraints that you should evaluate to see which item is causing the problem. This usually looks something like this:

Probably at least one of the constraints in the following list is one you don't want. Try this: (1) look at each constraint and try to figure out which you don't expect; (2) find the code that added the unwanted constraint or constraints and fix it. (Note: If you're seeing NSAutoresizingMaskLayoutConstraints that you don't understand, refer to the documentation for the UIView property translatesAutoresizingMaskIntoConstraints)

```
(
"*<NSAutoresizingMaskLayoutConstraint:0x6e5e9b0 h=-- v=-- &
UILabelContainerView:0x6e4f040.height == UIView:0x95e2a90.height>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e5e5a0 h=-& v=&-&
UILabelContainerView:0x6e4f040.height>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e5e5650 height>
UILabelContainerView:0x6e4f040.height>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e5e92f0 h=-- v=&-&
UILabelContainerView:0x6e4f040.height>",
"UIViewControllerWrapperView:0x6e9b0d0.height ==",
"UINavigationTransitionView:0x6e5b5660.height = 64>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e579b0 h=-- v=&-&
UILabelContainerView:0x6e4f040.height>",
"UIViewControllerWrapperView:0x6e9b0d0.height>",
"*<NSAutoresizingMaskLayoutConstraint:0x6e5ed40 h=-- v=-- &
V: [UIWindow:0x6e528a0(480)]>",
)
```