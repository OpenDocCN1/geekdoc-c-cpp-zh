```
struct ResultData (
 State state = idle;
 string last_string;
 int last_int = 0;
 );
 private:
 ResultData result;
 bool waiting = false;
 };
```

An `In_box` can accept text typed into it, and we can read that text as a string using `get_string()` or as an integer using `get_int()`. We can indicate that we are finished typing into the `In_box` by hitting keyboard return/enter key. Alternatively, we can bring up a button for the user to click when finished (using `show_buttons()`). A box that accepts input and generates output is often called a `dialog box`.

Our `In_box` is a bit complicated – apparently unnecessarily so – because it is written to support variations of dialog boxes that are beyond the scope of this book, such as pop-up dialog boxes. That’s a common phenomenon in widely used libraries: they are written to serve many users, and many of those users have needs that differ from our current needs. We should be tolerant of such complexity because we might be among those “other users” next year or later.

An `Out_box` is used to present some message to a user. In analogy to `In_box`’s `get` functions, we can put either integers or strings into an `Out_box`:

```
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