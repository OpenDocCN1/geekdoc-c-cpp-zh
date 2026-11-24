![](bbox=[0.196, 0.102, 0.773, 0.412])

Let's define a class for representing such windows. It is pretty straightforward:

```
struct Lines_window : Window {
    Lines_window(Point xy, int w, int h, const string& title );
    Open_polyline lines;
    private:
    Button next_button;     // add (next_x,next_y) to lines
    Button quit_button;
    In_box next_x;
    In_box next_y;
    Out_box xy_out;
    static void cb_next(Address, Address); // callback for next_button
    void();
    static void cb_quit(Address, Address); // callback for quit_button
    void quit();
};
```

The line is represented as an Open_polyline. The buttons and boxes are declared (as Buttons, In_boxes, and Out_boxes) and for each button a member function implementing the desired action is defined together with its "boilerplate" callback function.

Lines_window's constructor initializes everything: