```
Font(Font_type ff) :f(ff) {
int as_int() const { return f; }
private:
int f = courier;
};
```

The style of class definition used to define Font is the same as we used to define Color (§11.4) and Line_style (§11.5).

We can use that to make our text more prominent:

```
t.set_font(Font::helvetica,bold_italic);
t.set_color(Color::blue);
```

This produces:

![](bbox=[0.2, 0.33, 0.75, 0.65])

# 11.9 Mark

A Point is simply a location in a Window. It is not something we draw or something we can see. If we want to mark a single Point so that we can see it, we can indicate it by a pair of lines as in §11.2 or by using Marks (§11.6.4). That's a bit verbose, so we have a simple version of Marks that is initialized by a point and a character. For example, we could mark the centers of our circles from §11.7.4 like this:

```
Mark m1 (Point(100,200),'x');
Mark m2 (Point(150,200),'y');
Mark m3 (Point(200,200),'z');
```