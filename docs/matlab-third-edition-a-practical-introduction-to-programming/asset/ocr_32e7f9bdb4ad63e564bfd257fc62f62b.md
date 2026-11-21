![](bbox=[0.103, 0.118, 0.468, 0.338])

FIGURE 13.15 Simple graphical user interface with a static text box

The Figure Window shown in Figure 13.15 will appear in the middle of the screen. The static text box requires no interaction with the user, so although this example shows some of the basics, it does not allow any graphical interface with the user.

# 13.3.2 Text Boxes, Push Buttons, and Sliders

Now that we have seen the basic algorithm for a GUI, we will add user interaction.

In the next example we will allow the user to enter a string in an editable text box and then the GUI will print the user's string in red. In this example there will be user interaction. First, the user must type in a string and, once this happens, the user's

entry in the editable text box will no longer be shown, but, instead, the string that the user typed will be displayed in a larger red font in a static text box. When the user's action (which is called an event) causes a response, what happens is that a callback function is called or invoked. The callback function is the part in which the string is read in and then printed in a larger red font. This is sometimes called event-driven programming: the event triggers an action.

The callback function must be in the path; one way to do this is to make it a nested function within the GUI function. The algorithm for this example is as follows.

+   - Create the Figure Window, but make it invisible.
+   - Make the color of the figure white, put a title on it, and move it to the center.
+   - Create a static text box with an instruction to enter a string.
+   - Create an editable text box.
+     - The Style of this is 'edit'.
+     - The callback function must be specified as the user's entry of a string necessitates a response (the function handle of the nested function is used for this).
+   - Make the GUI visible so that the user can see the instruction and type in a string.
+   - When the string is entered, the callback function callbackfn is called. Note that in the function header, there are two input arguments, hObject and eventdata. The input argument hObject refers to the handle of the uicontrol object that called it; eventdata can store in a structure information about actions performed by the user (e.g., pressing keys).
+   - The algorithm for the nested function callbackfn is:
+     - make the previous GUI objects invisible