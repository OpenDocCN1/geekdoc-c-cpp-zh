```
private:
Application* app = nullptr;
Button quit_button; // a Widget
In_box next_xy; // a Widget
Out_box xy_out; // a Shape
void next();
void quit();
};
```

The line is represented as an Open_polyline. The buttons and boxes are declared (as Buttons, In_boxes, and Out_boxes), and for each button a member function implementing the desired action is defined. We decided to eliminate the “boilerplate” callback function and use lambdas instead.

```
Lines_window::Lines_window(Application& application, Point xy, int w, int h, const string& title)
: Window(xy,w,h,title),
application(application),
quit_button(Point(x_max()-70,0), 70, 20, "Quit", [this]{ (this)->quit(); }),
next_xy(Point(250,0), 50, 20, "next xy:", [this]{ (this)->next(); }),
xy_out(Point(10,10), "current (x,y): ")
{
attach(lines);
attach(quit_button);

next_xy.hide_buttons(); // a Qt input box comes with buttons; we decided to hide them
attach(next_xy);
next_xy.show(); // but we do want the box itself to show

xy_out.label.set_font_size(8); // use a smaller than default font
xy_out.data.set_font_size(8);
attach(xy_out);
}
```

That is, each Widget and Shape is constructed and then attached to the window. Note that the initializers are in the same order as the data member definitions. That’s the proper order in which to write the initializers. In fact, member initializers are always executed in the order their data members were declared. Some compilers (helpfully) give a warning if a base or member constructor is specified out of order.

```
void Lines_window::quit()
{
end_button.wait(); // don’t wait anymore
next_xy.dismiss(); // clean up
app->quit();
}
```

All the real work is done in the next_xy button’s next(): it reads a pair of coordinates, updates the Open_polyline, and updates the position readout: