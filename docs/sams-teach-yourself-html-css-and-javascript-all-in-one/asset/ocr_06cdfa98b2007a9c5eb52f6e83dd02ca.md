+   2. What does the window.setTimeout method do?
+   a. Executes a JavaScript statement after a delay
+   b. Locks up the browser for the specified amount of time
+   c. Sets the amount of time before the browser exits automatically

+   3. You're working with a document that contains three frames with the names first, second, and third. If a script in the second frame needs to refer to the first frame, what is the correct syntax?
+   a. window.first
+   b. parent.first
+   c. frames.first

+   4. What <iframe> code would produce a borderless <iframe> with a white background that encompasses 98% of the width of the page and is 250 pixels high?

# Answers

+   1. b. The window.confirm method displays a dialog box with OK and Cancel buttons.
+   2. a. The window.setTimeout method executes a JavaScript statement after a delay.
+   3. b. The script in the second frame would use parent.first to refer to the first frame.
+   4. Use the following code:
+   <iframe src="some_source.html" style="width:98%;height:250px;
+   border:none; background-color:#FFFFFF;">
+   <p>Put message here for people not able to see the inline
+   frame.</p>
+   </iframe>

# Exercises

+   Using timeouts and JavaScript to display date and time (which you learned earlier in this book), create a script to reload automatically every second or two to display a "live" clock.
+   Think of some ways you can use an <iframe> or two in your site—perhaps for an ad or perhaps to leverage the free Google Site Search that you can offer to your users. Leave room in your design for that element.