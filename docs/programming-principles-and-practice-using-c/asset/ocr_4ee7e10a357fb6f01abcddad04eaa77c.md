```
void change(Color c) { lines.set_color(c); }
// ... as before ...
};
```

Writing all of those almost identical callback functions and “action” functions is tedious. However, it is conceptually simple, and offering something that’s significantly simpler to type in is beyond the scope of this book. When a menu button is pressed, it changes the lines to the requested color.

Having defined the color_menu member, we need to initialize it:

```
Lines_window::Lines_window(Point xy, int w, int h, const string& title)
    :Window(xy,w,h,title),
      // ... as before ...
      color_menu(Point(x_max()-70,40),70,20,Menu::vertical,"color")
{
    // ... as before ...
    color_menu.attach(new Button(Point(0,0,0,0,"red",cb_red));
    color_menu.attach(new Button(Point(0,0,0,0,"blue",cb_blue));
    color_menu.attach(new Button(Point(0,0,0,0,"black",cb_black));
    attach(color_menu);
}
```

The buttons are dynamically attached to the menu (using attach()) and can be removed and/or replaced as needed. Menu::attach() adjusts size and location of the button and attaches them to the window. That’s all, and we get:

![](bbox=[0.2, 0.6, 0.78, 0.92])