```
amber.set_fill_color(Color::yellow);
green.set_fill_color(Color::black);
w.timer_wait(yellow_delay);
amber.set_fill_color(Color::black);
}
```

Now the traffic light slowly circles from red, to red and yellow, to green, to yellow:

![](bbox=[0.26, 0.25, 0.77, 0.44])

The w_timer_wait(yellow_delay) simply waits for 10,000 milliseconds (ten seconds):

```
void Window::timer_wait(int milliseconds)
{
    impl->timer_wait(milliseconds);
}
```

You can also add an action (“callback”) as an argument. That action is invoked after the delay.

```
void Window::timer_wait(int milliseconds, std::function<void()> cb)
{
    impl->timer_wait(milliseconds, cb);
}
```

One of the nice things about the callback model is that “the system” still looks out for other user actions while the animation runs. That way, Buttons, Menus, and such still work.

The traffic light example was the simplest we could think of but we are confident that you can think of more interesting ones. Remember that an application can have many windows, so we can have several independent animations running simultaneously. Also, between timer_wait()s, we can update several different “animated objects.”

# ## 14.7 Debugging GUI code

Once a GUI program starts working, it is often quite easy to debug: what you see is what you get. However, there is often a most frustrating period before the first shapes and widgets start appearing in a window or even before a window appears on the screen. Try this main():