# 14.5.2 Adding a menu

Let’s explore the control and communication issues raised by “control inversion” by providing a menu for our “lines” program. First, we’ll simply provide a menu that allows the user to change the color of all lines in the lines member variable. We add the menu color_menu and its callbacks:

```
struct Color_window : Lines_window {
    Color_window(Application& app, Point xy, int w, int h, const string& title);
    void change(Color c) { lines.set_color(c); }
private:
    Button menu_button;
};
```

Having defined the color_menu member, we need to initialize it:

```
Color_window::Color_window(Application& app, Point xy, int w, int h, const string& title)
    : Lines_window(app, xy, w, h, title) ,
      color_menu(Point{x_max() - 70, 40}, 70, 20, Menu::vertical, "color")
{
    color_menu.attach(make_unique<Button>(Point(0,0), 0, 0, "red", [&]{ change(Color::red); }));
    color_menu.attach(make_unique<Button>(Point(0,0), 0, 0, "blue", [&]{ change(Color::blue); }));
    color_menu.attach(make_unique<Button>(Point(0,0), 0, 0, "black", [&]{ change(Color::black); }));
    attach(color_menu);
}
```

The buttons are dynamically attached to the menu (using attach()) and can be removed and/or replaced as needed. Menu::attach() adjusts the size and location of the button and attaches it to the window. That’s all. After entering a few coordinate pairs and pressing ‘red’, we get:

![](bbox=[0.245, 0.545, 0.795, 0.865])