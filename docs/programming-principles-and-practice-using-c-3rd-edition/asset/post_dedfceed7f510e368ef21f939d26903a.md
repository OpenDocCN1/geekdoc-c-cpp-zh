
```cpp
Button::Button(Point xy, int w, int h, const string& label, Callback cb)
    :Widget(xy,w,h,label,cb)
{
    WidgetPrivate& w_impl = get_impl();
    QPushButton* button = new QPushButton();
    w_impl.widget = button;
    button->setText(fromStdString(label));
    QObject::connect(button, SIGNAL(PushButton::clicked, [this]{ do_it(); }));
}
```

That's all. The constructor contains all the (relatively) messy code connecting to Qt. For now, please just note that defining a simple Widget isn't particularly difficult. The call of connect() is the most interesting: It says that when someone clicks the button the callback do_it() is invoked.

We do not deal with the somewhat complicated and messy issue of how buttons (and other Widgets) look on the screen. The problem is that there is a near infinity of choices and that some styles are mandated by certain systems. Also, from a programming technique point of view, nothing really new is needed for expressing the looks of buttons. If you get desperate, we note that placing a Shape on top of a button doesn't affect the button's ability to function – and you know how to make a shape look like anything at all.

## 14.4.3 In_box and Out_box

We provide a Widget for getting text into our program:

```cpp
struct In_box : Widget {
    In_box(Point xy, int w, int h, const string& s, Callback cb);
    int get_int();
    string get_string();
    int get_int_keep_open();
    string get_string_keep_open();
    void attach(Window& win) override;
    void dismiss();
    void hide() override;
    void show() override;
    void hide_buttons();
    void show_buttons();
    enum State {idle, accepted, rejected};
    State last_result();
    void clear_last_result();
    string last_string_value();
    int last_int_value();

    struct ResultData {
        State state = idle;
        string last_string;
        int last_int = 0;
    };
  private:
    ResultData result;
    bool waiting = false;
};
```

An `In_box` can accept text typed into it, and we can read that text as a string using `get_string()` or as an integer using `get_int()`. We can indicate that we are finished typing into the `In_box` by hitting keyboard return/enter key. Alternatively, we can bring up a button for the user to click when finished (using `show_buttons()`). A box that accepts input and generates output is often called a `dialog box`.

Our `In_box` is a bit complicated – apparently unnecessarily so – because it is written to support variations of dialog boxes that are beyond the scope of this book, such as pop-up dialog boxes. That’s a common phenomenon in widely used libraries: they are written to serve many users, and many of those users have needs that differ from our current needs. We should be tolerant of such complexity because we might be among those “other users” next year or later.

An `Out_box` is used to present some message to a user. In analogy to `In_box`’s `get` functions, we can put either integers or strings into an `Out_box`:

```cpp
struct Out_box : Shape {
 enum Kind { horizontal, vertical };
 Out_box(Point p, const string& s, Kind k = horizontal);
 void set_parent_window(Window* win) override;
 void put(int);
 void put(const string&);
 void draw_specific(Painter& painter) const override;
 Text label;
 Text data;
 Kind orientation; // does the Label come before or above the data?
};
```

An `Out_box` is far simpler than an `In_box` because it doesn’t require interaction with the user, it simply displays a value. Therefore, an `Out_box` is just a Shape, whereas an `In_box` is a Widget. We could have provided `get_point()`, `get_complex()`, etc., but we did not bother because you can take the string, stick it into a `stringstream`, and do any input formatting you like that way (§9.11).

§14.5 gives examples of the use of `In_box` and `Out_box`.

## 14.4.4 Menu

We offer a very simple notion of a menu:

```cpp
struct Menu : Widget {
    enum Kind { horizontal, vertical };
    Menu(Point xy, int w, int h, Kind kk, const string& label);

    using Window::attach;     // attach the menu to the window

    int attach(Button& b);    // attach a named button to the menu
    int attach(unique_ptr<Button> p); // attach an unnamed button to the menu

    void show()       // show all buttons
    {
        for (auto&& x : selection)
            x->show();
    }

    void hide()       // hide all buttons
    {
        for (auto&& x : selection)
            x->hide();
    }

    void move(int dx, int dy)   // move all buttons
    {
        for (auto&& x : selection)
            x->move(dx,dy);
    }

private:
    Vector_ref<Button> selection;
    Kind k;
    int offset;

    void layoutButtons(Button& b);   // horizontal or vertical
    void layoutMenu();   // tells the Widget where the Menu is in the Window
};
```

A Menu is basically a vector of buttons. As usual, the Point xy is the top left corner. The width and height are used to resize buttons as they are added to the menu. For examples, see §14.5 and §14.5.2. Each menu button (“a menu item”) is an independent Widget presented to the Menu as an argument to attach(). In turn, Menu provides an attach() operation to attach all of its Buttons to a Window. The Menu keeps track of its Buttons using a Vector_ref (§17.7.3). If you want a “pop-up” menu, you have to make it yourself; see §14.5.2.

## 14.5 An example: drawing lines

![](img/6af7720f6819df1efc73b9c641320024_431_0.png)

This program allows a user to display a sequence of lines (an open polyline; §11.6.1) specified as a sequence of coordinate pairs. The idea is that the user repeatedly enters (x, y) coordinates in the “next_xy” box. Example: 100,200. Note that the comma is required and no parentheses are accepted. After each coordinate pair, the user hits return/enter keyboard key. The window above shows the result after entering four coordinate pairs: (50,50), (100,100), (100,200), (200,100).

Initially, the “current (x,y)” box is empty and the program waits for the user to enter the first coordinate pair. That done, the starting point appears in the “current (x,y)” box, and each new coordinate pair entered results in a line being drawn: a line from the current point (which has its coordinates displayed in the “current (x,y)” box) to the newly entered (x, y) is drawn, and that (x, y) becomes a new current point.

This draws an open polyline. When the user tires of this activity, there is the “Quit” button for exiting. That’s pretty straightforward, and the program exercises several useful GUI facilities: text input and output, line drawing, and multiple buttons.

Let’s define a class for representing such windows. It is pretty straightforward:

```cpp
struct Lines_window : Window {
    Lines_window(Application& application, Point xy, int w, int h, const string& title);
    Open_polyline lines;
    void wait_for_button();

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

```cpp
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

```cpp
void Lines_window::quit()
{
quit_button.wait(); // don’t wait anymore
next_xy.dismiss(); // clean up
app->quit();
}
```

All the real work is done in the next_xy button’s next(): it reads a pair of coordinates, updates the Open_polyline, and updates the position readout:
