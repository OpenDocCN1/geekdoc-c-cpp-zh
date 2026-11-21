The Figure Window shown in Figure 14.13 will appear in the middle of the screen. The static text box requires no interaction with the user.

In the next example, we will allow the user to enter a string in an editable text box, and then the GUI will print the user's string in red. In this example, there will be user interaction. First the user must type in a string, and once this happens the user's entry in the editable text box will no longer be shown but instead the string that the user typed will be displayed in a larger red font in a static text box. When the user's action (which is called an *event*) causes a response, what happens is that a *callback function* is called, or invoked. This is a *nested function* within the GUI function. The algorithm for this example is:

+   - Create the Figure Window, but make it invisible.
+   - Make the color of the figure white, put a title on it, and move it to the center.
+   - Create a static text box with an instruction to enter a string.
+   - Create an editable text box.
+     - The style of this is 'edit'.
+     - The callback function must be specified since the user's entry of a string necessitates a response (the function handle of the nested function is used).
+   - Make the GUI visible so that the user can see the instruction and type in a string.
+   - When the string is entered, the callback function *callbackfn* is called. Note that in the function header, there are two input arguments, *source* and *eventdata*. The input argument *source* refers to the handle of the *uicontrol* object that called it; *eventdata* can store in a structure information about actions performed by the user (e.g., pressing keys).
+   - The algorithm for the nested function *callbackfn* is:
+     - Make the previous GUI objects invisible.
+     - Get the string that the user typed. (Note: Either *source* or the function handle name *htext* can be used to refer to the object in which the string was entered.)
+     - Create a static text box to print the string in red with a larger font.
+     - Make this new object visible.

![](bbox=[0.53, 0.12, 0.9, 0.35])

# FIGURE 14.13 Simple GUI with a static text box

```
guiWithEditbox.m
function guiWithEditbox
% guiWithEditbox has an editable text box
% and a callback function that prints the user's
% string in red
```