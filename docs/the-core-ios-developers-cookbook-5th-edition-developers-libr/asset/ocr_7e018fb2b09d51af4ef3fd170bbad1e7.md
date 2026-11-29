# Searching for Text Strings

It takes little work to adapt Recipe 6-11 to search for text. To implement search, add a text field to your navigation bar and change the bar button to Find. Use NSSearchField's rangeOfString:options:range: method to locate the desired string. Be careful: The string you search for must not be nil. After finding the range of your target text (and assuming that the location is not NSNotFound), you can scroll the text view to the right position by calling scrollRangeToVisible:. Pass the range returned by the string method.

# Note

NSNotFound is a constant used to indicate that a range was not successfully located. Check the location field after a search to ensure that a valid value was set.

# Summary

This chapter introduces many ways to creatively use text in your iOS applications. In this chapter, you've read about controlling the keyboard and resizing views to accommodate text entry. You've discovered how to create custom input views and how to filter text and test it for valid entry. Before you leave this chapter, here are a few final thoughts to take away:

+   Don't assume that your users will or will not be using Bluetooth keyboards. Test your applications with hardware as well as software text entry.

+   Although accessory views provide a wonderful way to add extra functionality to your text-input chores, don't overdo the accessories. Keyboards on the iPhone and iPod touch already cover an overwhelming portion of the screen. Adding accessory views further diminishes user space. Where possible, go spartan and minimal in your accessory design.

+   Never assume that a user will use shake-to-undo, a feature of questionable value. Provide undo/redo support directly in your application's GUI, where the user can immediately recognize what to do rather than have to recall that Apple added that obscure feature and that it's available for use. Shake-to-undo should always supplement other undo/redo support, not replace it. Undo/redo buttons are a best-case scenario for accessory views.

+   Even though you might not be able to construct a perfect regular expression to test user input, don't discount regular expressions that are good enough to cover most cases. And don't forget that you can always use more than one regular expression in sequence to test different approaches to the same problem.

+   Check out the new features offered in Text Kit. Text Kit is much more approachable than Core Text and brings substantial functionality and flexibility to text rendering and text input.