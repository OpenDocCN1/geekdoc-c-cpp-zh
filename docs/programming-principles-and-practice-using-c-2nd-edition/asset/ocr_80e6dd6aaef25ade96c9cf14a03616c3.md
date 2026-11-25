+   16.1 User interface alternatives
+   16.2 The "Next" button
+   16.3 A simple window
+   16.3.1 A callback function
+   16.3.2 A wait loop
+   16.3.3 A lambda expression as
+   a callback
+   16.4 Button and other Widgets
+   16.4.1 Widgets
+   16.4.2 Buttons
+   16.4.3 In and Out box
+   16.4.4 Menus

+   16.5 An example
+   16.6 Control inversion
+   16.7 Adding a menu
+   16.8 Debugging GUI code

# 16.1 User interface alternatives

Every program has a user interface. A program running on a small gadget may be limited to input from a couple of push buttons and to a blinking light for output. Other computers are connected to the outside world only by a wire. Here, we will consider the common case in which our program communicates with a user who is watching a screen and using a keyboard and a pointing device (such as a mouse). In this case, we as programmers have three main choices:

+   Use console input and output: This is a strong contender for technical/professional work where the input is simple and textual, consisting of commands and short data items (such as file names and simple data values). If the output is textual, we can display it on the screen or store it in files. The C++ standard library iostreams (Chapters 10–11) provide suitable and convenient mechanisms for this. If graphical output is needed, we can use a graphics display library (as shown in Chapters 12–15) without making dramatic changes to our programming style.

+   Use a graphical user interface (GUI) library: This is what we do when we want our user interaction to be based on the metaphor of manipulating objects on the screen (pointing, clicking, dragging and dropping, hovering, etc.). Often (but not always), that style goes together with a high degree of graphically displayed information. Anyone who has used a modern computer knows examples where that is convenient. Anyone who wants to match the “feel” of Windows/Mac applications must use a GUI style of interaction.

+   Use a web browser interface: For that, we need to use a markup (layout) language, such as HTML, and usually a scripting language. Showing how to