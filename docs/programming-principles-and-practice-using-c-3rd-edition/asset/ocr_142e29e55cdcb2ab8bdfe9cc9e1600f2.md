```
Button::Button(Point xy, int w, int h, const string& label, Callback cb)
    :Widget(xy,w,h,label,cb)
{
    WidgetPrivate& w_impl = get_impl();
    OPushButton* button = new QPushButton();
    w_impl.widget = button;
    button->setText(fromStdString(label));
    QObject::connect(button, SIGNAL(PushButton::clicked, [this]{ do_it(); }));
}
```

That's all. The constructor contains all the (relatively) messy code connecting to Qt. For now, please just note that defining a simple Widget isn't particularly difficult. The call of connect() it the most interesting: It says that when someone clicks the button the callback do_it() is invoked.

We do not deal with the somewhat complicated and messy issue of how buttons (and other Widgets) look on the screen. The problem is that there is a near infinity of choices and that some styles are mandated by certain systems. Also, from a programming technique point of view, nothing really new is needed for expressing the looks of buttons. If you get desperate, we note that placing a Shape on top of a button doesn't affect the button's ability to function – and you know how to make a shape look like anything at all.

# 14.4.3 In_box and Out_box

We provide a Widget for getting text into our program:

```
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
```