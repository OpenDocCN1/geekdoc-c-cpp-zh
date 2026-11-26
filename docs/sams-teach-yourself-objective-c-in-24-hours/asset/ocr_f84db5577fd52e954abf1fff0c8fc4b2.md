# # Workshop

# ## Quiz

+   1. How do you make certain that a message you are sending is valid?
+   2. NSInvocation converts an Objective-C message to what?

# ## Quiz Answers

+   1. Package it in a selector and test it against the receiver with respondsToSelector.
+   2. NSInvocation converts an Objective-C message to an object.

# ## Activities

Explore the sample code on developer.apple.com to see how you can use selectors. Good choices are the following:

+   - Use any of the Xcode storyboard templates on iOS and search for the code that implements bar button items. (Often it is in viewDidLoad.) You'll see how selectors are attached to these buttons.
+   - Look at the MenuMadness sample code to see how selectors are attached to menu commands on OS X.