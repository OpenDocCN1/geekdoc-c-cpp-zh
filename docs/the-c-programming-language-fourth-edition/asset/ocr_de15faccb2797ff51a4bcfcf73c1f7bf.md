# Window_with_border

# Window_with_menu

# Clock

The draw() functions can now be defined using the own_draw() functions, so that a caller of any draw() gets Window::draw() invoked exactly once. This is done independently of the kind of Window for which draw() is invoked:

```
void Window_with_border::draw()
{

Window::draw();

own_draw(); // display the border
}
```

```
void Window_with_menu::draw()
{

Window::draw();

own_draw(); // display the menu
}
```

ptg10564057

```
void Clock::draw()
{

Window::draw();
```