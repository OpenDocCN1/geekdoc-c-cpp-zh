```
int x = pb->get_value(); // use the Ival_box
// ...
}
else {
// ...oops! cope with unexpected event ....
}
}
```

One way of explaining what is going on here is that **dynamic_cast** translates from the implementation-oriented language of the user-interface system to the language of the application. It is important to note what is *not* mentioned in this example: the actual type of the object. The object will be a particular kind of **Ival_box**, say, an **Ival_slider**, implemented by a particular kind of **BBwindow**, say, a **BBSlider**. It is neither necessary nor desirable to make the actual type of the object explicit in this interaction between “the system” and the application. An interface exists to represent the essentials of an interaction. In particular, a well-designed interface hides inessential details.

Graphically, the action of pb=dynamic_cast<Ival_box*>(pw) can be represented like this: pw

+   - BBwindow
+   - Ival_box
+   - pb
+   - BBslider
+   - Ival_slider