system" so we wrote one ourselves. Seeing how that is done is the first step in understanding GUI programming.

# 14.3 A simple window

Basically, "the system" (which is a combination of a GUI library and the operating system) continuously tracks where the mouse is and whether its buttons are pressed or not. A program can express interest in an area of the screen and ask "the system" to call a function when "something interesting" happens. In this particular case, we ask the system to call one of our functions (a "callback function") when the mouse button is clicked "on our button." To do that we must

+   - Define a button
+   - Get it displayed
+   - Define a function for the GUI to call
+   - Tell the GUI about that button and that function
+   - Wait for the GUI to call our function

Let's do that. A button is part of a Window, so (in Simple_window.h) we define our class Simple_window to contain a member next_button:

```
struct Simple_window : Window {
    Simple_window(Point xy, int w, int h, const string& title);
    Simple_window() {}
    void wait_for_button();
private:
    Button next_button;
};
```

Obviously, Simple_window is derived from Graph_lib's Window. All our windows must be derived directly or indirectly from Graph_lib::Window because it is the class that (through Qt) connects our notion of a window with the system's window implementation. For details of Window's implementation, see Window.h on www.stroustrup.com/programming.html.

Our button is initialized in Simple_window's constructor:

```
Simple_window::Simple_window(Point xy, int w, int h, const string& title)
    : Window(xy,w,h,title),
    next_button(Point(x_max()-70,0), 70, 20, "Next", [](i){
    attach(next_button);
}
```

Unsurprisingly, Simple_window passes its location (xy), size (w,h), and title (title) on to Graph_lib's Window to deal with. Next, the constructor initializes next_button with a location (Point(x_max()-70,0)); that's roughly the top right corner), a size (70,20), a label ("Next"), and an action [](i). The first four parameters are exactly parallel to what we do for a Window: we place a rectangular shape on the screen and label it.

The {} is the minimal action. It is a lambda (§13.3.3, §21.2.3) indicating nothing is to be done. That implies that the processing simply continues after the button has been pressed ("clicked"). An action defined in our program that is invoked by the system in response to some user-action