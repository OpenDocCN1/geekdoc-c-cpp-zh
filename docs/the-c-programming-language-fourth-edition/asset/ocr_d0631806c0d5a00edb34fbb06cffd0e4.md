```
class Window {
// ...
virtual void set_color(Color) = 0;
// set background color
virtual void prompt() = 0;
};

class Window_with_border : public virtual Window {
// ...
void set_color(Color) override;
// control background color
};

class Window_with_menu : public virtual Window {
// ...
void prompt() override;
// control user interactions
};

class My_window : public Window_with_menu, public
Window_with_border {
// ...
};
```